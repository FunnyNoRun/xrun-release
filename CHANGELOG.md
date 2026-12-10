# 更新日志

本文件记录 x-run-cli 的版本变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

发布时，每个 Release 的正文会自动取自本文件对应版本段落；
公开仓库（[FunnyNoRun/xrun-release](https://github.com/FunnyNoRun/xrun-release)）
上的发布版为「限时版」，**自构建起 14 天有效**，过期后请到该仓库下载最新版本。



## [v0.4.1] - 2026-12-10

### 新增

- **MCP服务器**

## [v0.4.0] - 2026-11-19

### 修复

- **适配乐跑 Android 4.3.3（version=233）**：快捷登录、跑步提交等新校验接口
  的动态字段改为 `AES(UMID + md5(timestamp))`，key/iv 按 `timestamp % 15`
  轮换；`quickLoginV339` 的 `openid` / `accesstoken` 先按 `nonce % 10`
  加密再参与签名。旧版直接提交明文凭据或 `md5(ts*2)` 会被服务端拒绝
  （表现为「登录 openid 为空」或「上传数据失败」）。
- **`record_str` 按 4.3.3 计算**：`school_id` 与 `uid` 先做**数值相加**再转
  字符串，而不是直接字符串拼接。
- **响应解密改为按 `is_encrypt` 判断**：仅当 `is_encrypt=1` 时解密 `data`，
  避免把明文响应当成密文。
- **请求密文使用 Android Base64.DEFAULT**：每 76 字符换行并带末尾 LF，
  与官方 App 的字节格式保持一致。

### 新增

- 每个账号固化 32 位十六进制 UMID（随设备指纹落库，老库自动补生成），
  `profile reset-device` 会同时重置 UMID。
- `stopRunV278` 补齐 4.3.3 字段：`is_timeout_zfb`、`run_face_verify_id`、
  `start_time_face`；提交时间以 `getTimestampV278` 返回的服务端时间为基准。

## [v0.3.2] - 2026-11-13

### 修复 

- 协议版本不匹配导致qqlogin 读取不到openid 登陆失败的bug

## [v0.3.1] - 2026-11-08

### 修复

- **里程上报精度与服务端对齐**：`stopRunV278` 的 `distance` 此前固定保留
  1 位小数，而服务端按小数点后 2 位处理里程，出现「设定 1.8/1.83/1.9 →
  记录 1.9/1.9/2.0」的整体 +0.1km 偏移。现改为固定 2 位小数，
  实测设定距离与服务器返回距离一致。

## [v0.3.0] - 2026-11-08

### 修复

- **`run` 提交一直返回 `status=100`「上传数据失败」**：服务端要求 `file_img`
  非空，缺截图时一律拒绝，且不创建任何记录。现在缺少截图会在**上传前**
  直接报错并说明原因，不再白白消耗一次 OSS 上传和一次提交。
  对照实验（2026-10-27，同一账号/设备/1800m·620s）：带截图 → `status=0`、
  记录 136470；不带截图 → `status=100`、无记录。
- **轨迹生成器重写**：循环模式（`--track-mode loop`）此前会在每圈接缝处
  用一条直线跨区域补齐，既穿过地图、又让里程虚高。现在改为按真实弧长
  拼装，超过基准长度时若基准轨迹首尾不闭合则直接拒绝生成，不再用直线
  硬凑。里程改为按真实弧长累积，修正余数段切片与整公里标记。
- **`record_str` 字段算法还原**：历史实现用的是 32 位随机十六进制，
  与真实算法无关。现已按逆向结果实现：`md5(school_id + uid + timeStr + 盐)`，
  盐从 App 的 W8 数组中按 `uid % 10` 选取。
- **`getTimestampV278` 前置流程补齐**：该接口此前完全未被调用。
  现在提交前会调用两次（先取服务端基准时间，再预注册打卡点），
  第二次响应中的 `str` 必须原样填入 `stopRun` 的动态字段，服务端会校验；
  自行构造的值会被拒绝。
- **打卡坐标偏移**限制在真实取值区间内。

### 新增

- 轨迹扰动参数：`--drift-meters`（坐标漂移）、`--speed-jitter`（速度抖动）、
  `--speed-decay`（终点速度衰减）、`--min-speed` / `--max-speed`（绝对限速）、
  `--seed`（随机种子，为 0 时每次自动取新种子）。
  **默认值全部为 0，不改变原有行为**，需要时再显式开启。
- `--track-mode` 支持 `loop`（同向循环），要求基准轨迹首尾闭合。

### 变更

- `run` 的 `--image` 说明补上了「缺失会返回 `status=100`」，并提示可直接
  复用带截图的历史记录。
- 测试中不再包含真实身份数据；版本号统一由构建期注入。

## v0.2.1 - 2026-10-23

### 变更

- `wxlogin`：微信扫码登录改走**微信开放平台官方扫码接口**（`connect/sdk/qrconnect`
  出码 + `long.open.weixin.qq.com/connect/l/qrconnect` 长轮询），不再依赖私有协议子模块。
  - 终端二维码下面会额外打印直链 `https://open.weixin.qq.com/connect/qrcode/<uuid>`，
    图片可直接在浏览器打开，方便换设备扫码。
  - 应用级 `access_token` / `sdk_ticket` 落盘缓存到 `<数据目录>/wechat_qr_cache.json`
    （2 小时有效、提前 120 秒刷新），避免每次登录都刷新微信全局 token。
  - 仓库移除 `wechatdll` 依赖与 `sdk/weauth-protocol` 子模块，构建与 CI 不再需要
    `SUBMODULE_TOKEN`，克隆下来即可 `go build ./...`。

## [v0.2.0] - 2026-10-14

### 新增

- **多账号**：同一个本地库里保存多个乐跑账号，随时切换。
  - `xrun account list` 列出全部账号（标记当前）；`xrun account current` 查看当前账号。
  - `xrun account switch [账号]` 切换当前账号（不带参数时交互选择），
    引用支持 ID / KEY / uid / 学号 / 展示名。
  - `xrun account remove [账号]` 删除账号及其区域 / 历史 / 记录缓存（轨迹文件保留）。
  - `xrun account cache list|clear [账号]` 查看 / 清理各账号的本地缓存。
  - 全局 `--account <ref>`（或环境变量 `XRUN_ACCOUNT`）可让**单次命令**使用指定账号，
    不影响当前账号。
  - `qqlogin` / `wxlogin` 新增 `--label` 给账号起个展示名。
- **跨账号数据隔离**：账号相关的表（区域、跑步 / 签到历史与留痕、默认轨迹、默认签到点）
  全部按 `account_id` 隔离；本地轨迹文件全局共享。同一 uid / openid 再次登录会复用原账号
  （保留其缓存与偏好），新账号才新建并自动切为当前。
- **旧库自动迁移**：升级后首次运行会把旧的单行 `profile` 档案转成一条账号，
  旧数据一并归属该账号并设为当前，无需手动处理。

## v0.1.5 - 2026-10-13

### 修复

- `contact`：修复私信面板与常规 IM 不一致的头像布局 —— 对方头像现在贴齐中间分割线、
  自己的头像贴齐最右（此前两者都因列坐标换算错误而错位）；短消息正文也会主动让出
  头像列，不再压到头像上。
- `contact`：修复首次进入时第一个会话显示「暂无消息」、需要切走再切回才加载的问题
  （现在进入即加载当前选中的会话）。
- `contact`：修复切换会话或每敲一个字符时头像反复重载闪烁的问题 —— 头像解码 / 编码
  结果改为缓存，整帧绘制包进终端「同步刷新」一次性提交。
- `contact`：底部输入框改成带边框的多行输入栏，更容易看清。
- `contact`：消息加载失败不再静默，底部提示失败原因，并可用 Ctrl-R 重试。

### 新增

- `contact`：全屏私信面板 —— 左侧会话列表（含最后一条消息摘要）、右侧消息流、底部输入框，
  支持 ↑↓ 选择、Enter 打开/发送、鼠标点击与滚轮、Ctrl-N 新建会话、Ctrl-R 刷新、Esc 退出。
  自己的消息右对齐、对方的左对齐；消息之间留空行。会话与消息按 uid 补齐昵称，
  终端支持内联图片（kitty / iTerm2 / Sixel）时显示头像，不支持则静默降级。
- 登录成功（qqlogin / wxlogin）后展示自己的头像（终端支持时）。
- `msg`：私信命令 —— `msg send` 发消息、`msg history` 消息记录、`msg list` 会话列表。
- `social`：个人主页三件套 —— `social nickname` 改昵称、`social avatar` 改头像
  （自动上传图片到 OSS）、`social post` 发动态。

## [v0.1.4] - 2026-10-13

### 新增

- `rank`：新增排行榜命令，查看乐跑排行榜。
- `courses`：新增 `class` 系列命令，浏览本学期全部课程。
- `version`：新增版本命令，展示版本号与限时版剩余有效期。

### 变更

- 终端二维码支持内联图片，并收窄白边。

### 发布

- 发布拆分为两套产物：私有仓库保留完整发布（永久可用），
  公开仓库 `xrun-release` 发布限时版（14 天有效期，构建期注入时间戳）。
- 两处 Release 正文均同步本 CHANGELOG 的对应版本说明。

## [v0.1.3] - 2026-10-12

### 新增

- `identity`：登录后拉取并展示个人信息。

### 修复

- `runner`：修复跑步时间 / 速度 / 里程限制。

### 变更

- `ui`：优化 TUI 显示。

## [v0.1.2] - 2026-10-11

### 新增

- `history`：跑步 / 签到历史本地缓存与增量同步。

### 修复

- `ui`：交互选择器首行被宽缩进。

## [v0.1.1] - 2026-10-11

### 新增

- `qqlogin` / `wxlogin`：QQ 扫码登录、微信扫码登录（集成 weauth 协议引擎）。
- `run`：跑步流程（轨迹导入、时间 / 速度 / 里程限制、服务器时间窗校验）。
- `sign`：签到与体育课，统一「先选地点后选历史」流程。
- 固定设备指纹、`lp_token` 自动续期与基础配置管理。
- 美化 TUI，新增历史记录驱动的跑步 / dump / set-track。

### 修复

- `qqlogin`：带上扫码会话 cookie，修复扫码无回调。
- 登录支持 `--accesstoken`，并按服务器语义重做签到点字段。
- 微信凭据获取后退出车载版登录。

### 构建

- weauth 协议改为静态链接，六端统一交叉编译。

[未发布]: https://github.com/FunnyNoRun/x-run-cli/compare/v0.1.4...HEAD
[v0.1.4]: https://github.com/FunnyNoRun/x-run-cli/compare/v0.1.3...v0.1.4
[v0.1.3]: https://github.com/FunnyNoRun/x-run-cli/compare/v0.1.2...v0.1.3
[v0.1.2]: https://github.com/FunnyNoRun/x-run-cli/compare/v0.1.1...v0.1.2
[v0.1.1]: https://github.com/FunnyNoRun/x-run-cli/compare/aebffce...v0.1.1
