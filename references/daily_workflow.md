# 日常取数 → 转换 → 校验 → 交付 SOP（佳明 ↔ 高驰）

> 反复执行的固定流水线。每条「拉取某日跑步转另一平台」均按本文走，不临场发挥、不逐字段打补丁。
> 所有账号、token、设备序列号、活动 ID、本机路径均**不写入本文件**（见 §七 脱敏清单）。

---

## 一、路线决策（按交付去向，不按文件来源）

| 用户需求 | 取数 | 转换命令 | 交付 |
|---|---|---|---|
| 佳明跑步 → 高驰 | 佳明 MCP `download_activity_file` 导原始 FIT | `fit_convert_by_template.py <源.fit> <出.fit> --to coros_apex4 --from garmin_watch` | `<活动ID>_ACTIVITY_COROS.fit` |
| 高驰跑步 → Garmin Connect | 高驰 MCP / 备用通道取原始 FIT | `inject_garmin_device.mjs apply <源.fit> --device <key> --out <出.fit>` | `<活动ID>_ACTIVITY_GARMIN.fit` |
| 佳明 zip / 活动开错类型 | 解 zip 取内部 FIT | 先字节级改 `sport`（§四），再走佳明→高驰 | 同上 |
| 佳明/高驰多条按日期筛 | 活动列表筛跑步、排除步行 | 逐条套上表 | 每条一个 `.fit` |

**两个禁令**（重申）：`--to garmin_watch` 产物禁止传 Connect；字节级合并产物禁止直传 Connect。用户说「改佳明 / 传 Connect」只走注入路线。

---

## 二、Step 1 取数

### 佳明（中国区）
1. 用 MCP `get_activities` / `get_activities_by_date` 按日期锁定活动 ID，筛选运动类型（**跑步**，排除步行/骑行）；时间一律按**北京时间 UTC+8** 呈现（FIT 内部存 UTC，勿改）。
2. `download_activity_file` 取原始 FIT 存 `%TEMP%`；用户给 zip 时先解出内部 `*_ACTIVITY.fit`。
3. 部署、版本坑（`garminconnect >= 0.3.20`）见 `garmin_mcp.md`。

### 高驰
1. 用 MCP `querySportRecords` 按日期筛跑步（`limit` 够用即可），`queryActivityFitFileDownloadUrls` 取 OSS 直链后直接下载（免鉴权），校验偏移 8–12 字节 magic `.FIT`；也可 `downloadActivityFitFiles`。
2. 链接参数坑（`labelId` 单数 + `sportType`）、每日额度见 `coros_mcp.md`。

### 高驰 MCP 不可用时的备用通道（OAuth 丢失 / C-LINK 迁移后）
原理：从本机桌面客户端的加密凭据缓存解出账号会话，调官方接口取 FIT 直链。**仅在本机内存使用，绝不落盘到 skill、对话或仓库**。
1. 解本机客户端 `Local State` 的 `os_crypt.encrypted_key`（DPAPI）→ 得到 AES-GCM key。
2. 解密 `studio/coros-account.bin`，得到账号与 `pwdHash`。
3. `POST https://teamcnapi.coros.com/account/login`，body `{"account":<账号>,"accountType":2,"pwd":<pwdHash>}`，得 `accessToken`（会使网页端下线，手机 APP 不受影响）。
4. 带 `accesstoken` 与对应 cookie 头：`GET /activity/query?size=20&pageNumber=1&startDay=yyyyMMdd&endDay=yyyyMMdd&modeList=` 取活动列表。
5. `POST /activity/detail/download?labelId=<活动ID>&sportType=100&fileType=4`（body `{}`）取 `data.fileUrl`，直接 fetch 该 OSS 直链。
6. 恢复 MCP 仍是首选；本通道只是取数兜底，不参与改 FIT。

---

## 三、Step 2 转换

### 佳明 → 高驰（规范重建）
```bash
python scripts/fit_convert_by_template.py <源.fit> <出.fit> --to coros_apex4 --from garmin_watch
```
- 规范固定取 `coros_apex4`（lap f39 / session f6 已声明 `subSport`）；`sport` / `subSport` 按源透传：操场跑 `running/track` → 高驰 `103` 运动场跑步；`generic` → `100` 户外跑。**字段名是 camelCase `subSport`**，写成 `sub_sport` 会静默失效。
- 不改距离/速度/时间/心率，不采指纹、不拉服务端佐证。
- 全马等长活动可能触发工具超时，但产物已写完：单独补跑 §三 校验即可，不必重转。

### 高驰 → 佳明（设备身份注入）
```bash
node scripts/inject_garmin_device.mjs apply <源.fit> --device <key> --out <出.fit>
```
- `<key>` 取自私有区 `~/.workbuddy/private/garmin_devices.json`（用 `extract <真机.fit> --name <key>` 收集；无真机文件不可编造 Unit ID）。
- 官方 SDK 全量重编码会剥离第三方私有段并写入单条真实身份；`apply` 日志中「剥离第三方 developer 私有字段 (制造商=undefined ≠ …)」是字段名映射误报，不影响结果。
- 上传 Connect 前删旧活动破缓存；Connect「装备」为手动关联项，FIT 无此字段。

---

## 四、特殊输入：步行误开类型

用户明确「实际是跑步、开错类型」时，**只改类型、不动运动数据**：
1. 字节级把 `sport` 从 `walking(0x0b)` 改 `running(0x01)`，命中 session / lap / sport 消息中所有 `sport` 字段（典型 5 处）；`sport` 之外一字节不改。
2. 重算 header CRC + file CRC（Garmin 半字节表 / `fitdecode.utils.compute_crc`）。
3. 把修正后的 FIT 当源文件，按 §三 走标准转换与 §五 全量校验。

---

## 五、Step 3 校验四件套（全过才交付）

| # | 检查 | 命令 / 方法 | 判据 |
|---|---|---|---|
| 1 | 规范门禁 | `fit_conformance_check.py <产物> --temp coros_apex4 --src <源.fit>` | FAIL=0 |
| 2 | 全维度比对 | `fit_diff_vs_template.py <产物> --temp coros_apex4 --src <源.fit>` | 结构差异=0，速度/海拔逐点一致 |
| 3 | FIT QA | `fit_qa.py <产物>` | 0 FAIL（误报按下方分流）|
| 4 | 官方 SDK | `@garmin/fitsdk` `Decoder.read()` | `checkIntegrity()=true`、解码 0 error |

传 Connect 额外验硬约束 13 三判据：`protocol_version=0x02` / `device_info` 恰好 1 条且 `sourceType=local` / `file_id.serialNumber` 为真实 Unit ID。

**SDK 校验脚本（临时目录重建）**：临时目录清理后可能丢失，放 `%TEMP%` 即可，内容为 `file://` 绝对路径 import `<skill>/node_modules/@garmin/fitsdk/src/index.js`，`new Decoder(new Stream(arrayBuffer))`，读 `{messages, errors}`，统计 `errors.length` 与 `checkIntegrity()`。不入库。

### 源固有失败分流（关键，勿改数据凑规则）
门禁 / diff / QA 出现 FAIL 时，**用同一套判据比对源与产物**：
- 源与产物**同值 FAIL** → 源固有特征导致规则不适用，判**规则误报**，照常交付并在汇报中注明，绝不修改真实数据。
- 源 PASS 而产物 FAIL → 才是转换 bug，回退修转换。

已知误报（无需逐条复现）：
- T08 短圈 / 过大圈：间歇课表圈、400m 操场圈、手动圈；
- 源 HR=0 导致门禁 HR 判据 FAIL；
- 短活动 event 布局数不足（模板节奏第 3 条起才用第二布局）；
- fitdecode 对 `subSport` 字段名的 warning。

### 最快 1KM 专题纪律（已结题）
日常转换**只做上述文件质量校验**：不采指纹、不拉服务端佐证、不等待回报更新台账。网页详情 `Best Kilometer` 为空不等于没生成（400m 操场圈使 `type=2` 组 `fast=[]`，APP 读 `type=10` 仍显示），除非用户主动报反例，不重启观测。

---

## 六、Step 4 交付与汇报

- 交付**只给一个 `.fit`**，落桌面，命名 `<活动ID>_ACTIVITY_COROS.fit` 或 `<活动ID>_ACTIVITY_GARMIN.fit`；中间文件、源 FIT、临时脚本全放 `%TEMP%`。
- 预览 HTML 先问后给。
- 汇报要点（北京时间 UTC+8）：活动名与起止时间、距离 / 计时 / 均心率 / 圈数、产物路径、四件套结论（若有误报，注明「源与产物同值，规则误报」）。

---

## 七、脱敏清单（提交 GitHub 前必查）

- ❌ 真实账号、邮箱、密码、`pwdHash`、`accessToken`、cookie、OAuth token 文件；
- ❌ 真实设备 Unit ID / 序列号（含 raw hex 中的 serial 字节）、真实 `labelId` / 活动 ID / OSS 用户目录 ID；
- ❌ 个人本机绝对路径（用 `~` / `%TEMP%` / `<skill>` / `<key>` 占位）；
- ❌ 真实轨迹、活动详情、长期观测台账（存工作区记忆，不进 skill）。
- ✅ 公开可写：官方文档 URL、接口路径、参数名、依赖版本、错误原理、脱敏后的命令模板。
