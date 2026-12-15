# 实机兼容记录

证据只含脱敏信息。路径以 `~` 表示当前用户目录。第 0 阶段原始记录见 [Phase0-Evidence.md](Phase0-Evidence.md)。

## 支持矩阵

| macOS / CPU | Xcode / Swift | Claude 版本及构建号 | CC Switch | 多开 / 激活 | 3P / 模型 | Finder / Dock | 更新 / 回退 | 结论与证据 |
|---|---|---|---|---|---|---|---|---|
| 27.2.1 (26B131) / Apple Silicon arm64 | 27.1 (27A9275) / 6.4 | 19.9903.1（19.9903.1），团队 Q6L2SF6YDW | 已安装，未实测切换 | 通过 | 通过（自动发现 14 个模型；应用内流式会话待人工） | 入口蓝色通过；实验模式运行中 Dock 蓝色通过 | 副本过期判定模拟通过；切回普通模式实机通过 | 2026-12-15，见下表 |

Intel 未验证。

## 验收结果分列

### 实际通过（真机，真实 Claude）

| ID | 内容 | 证据 |
|---|---|---|
| 第 0 阶段 | 默认 Claude 运行时以 `--user-data-dir=<B>` 启动第二个实例；读取自身 T = B + `-3p`；本机替身网关与真实 HostXium 测试网关均 healthy；APFS 克隆；副本换色后 Dock 显示染色图标 | Phase0-Evidence.md |
| 首个验收场景 | Release 版 PrismDock 界面新建 HostXium（蓝色、Gateway、Bearer、`https://hostxium-t.thevast.uk`）→ 生成 `/Applications/Claude HostXium.app` | `RealMachineUITests/HostXiumRealMachineTests` 通过；入口 Info.plist 含 `PrismDockProfileID`，`codesign --verify --strict` 通过 |
| A15 | PrismDock 退出、原版保持运行（PID 48692）时 `open` 入口：新进程参数 `--user-data-dir=~/Library/Application Support/Claude-HostXium`，runtime.json `confirmed`，入口自行退出；再双击两次仍为同一 PID 且被激活为前台；退出 HostXium 后再打开得到新 PID、同一 B，无需重新输入 | ps / lsappinfo / runtime.json |
| A16（部分） | Claude 日志：`inference apiHost=https://hostxium-t.thevast.uk/`、`Model discovery: 14 found`、`ConfigHealth healthy`；测试网关 `POST /v1/messages` 流式请求 200，事件 message_start…message_stop 齐全 | Claude 日志、curl（只记录状态码与事件类型） |
| A18 | 入口图标为蓝色（白色星形保留）；Spotlight 可搜到入口；实验模式：副本 `codesign --verify` 与 `spctl` 通过，`--strict` 不通过（Finder 图标元数据），运行中 Dock 图标为蓝色、原版为橙色，⌘Tab 未单独截图 | 截图、clone.json（`strictVerifyPassed: false`） |
| 写操作 | HostXium 运行中「切回官方登录」→ 弹出「请求退出并保存」→ 仅退出 HostXium（原版不受影响）→ 保存 → 「启用受管网关」无需重输密钥；无残留事务 | `ConnectionRealMachineTests` |
| 关闭实验模式 | 切回普通模式后只移除有回执的副本，HostXium 配置文件哈希不变，入口改为启动原版 | `DisableExperimentalRealMachineTests` + shasum |
| 默认目录保护 | 全过程默认 `Claude/claude_desktop_config.json` 与 `Claude-3p/configLibrary/_meta.json` 的 mtime 保持 2026-11-04 | stat |
| A20（实机部分） | 真实 Token 只出现在 `Claude-HostXium-3p/configLibrary/<受管条目>.json`；清单、入口、事务目录、构建产物、Claude 日志中均未出现 | grep |

### 模拟通过（自动化，临时根目录 / 测试替身）

| ID | 覆盖 |
|---|---|
| A01 | 合法/非法标识、保留名、`-3p`、路径穿越、大小写重名，`2` 与 `20` 不互相匹配（`SlugAndPathTests`） |
| A02 | 两实例分别 bearer / x-api-key，重复保存不重复条目，B/T 一致，默认目录零写入（`ConfigServiceTests`） |
| A03 | HTTPS 前缀保留、本机 IPv4/IPv6/localhost、LAN HTTP、无效端口、尾部 `/v1` 等需确认，错误零写入 |
| A04 | 模型保序去重、空值、超过 200、切回自动清除限制、关闭发现需确认、保留扩展字段 |
| A05 | MCP、CC Switch、未知字段、加密凭据：外部文件字节不变，合并文件未知字段语义与键顺序不变 |
| A06 | 切官方、再次启用、删除当前/非当前受管网关、重复删除无副作用，外部 appliedId 不被误清 |
| A07 | 坏 JSON、重复条目 ID、符号链接文件与目录、未知同名应用：拒绝且既有文件不变 |
| A08 | 4 个写入步骤 × 前/后 × 磁盘满/取消/崩溃/第三方改动共 32 组：回滚或恢复到一致状态，第三方内容不被覆盖，无长期明文备份 |
| A09 | 真实 LaunchServices：两个生成入口 + 管理器并发启动同一 UUID 只产生一个 FakeClaude 主进程，其余请求激活同一 PID（`LaunchIntegrationTests`） |
| A10 | Helper 排除、默认实例、双 PID、路径空格、无法读取参数、副本缺失目录参数均正确区分；请求退出只针对已确认 PID，原版替身不被退出 |
| A11 | 7 色色相误差 < 6°，白色/灰色/透明不变，半透明边缘无暗边，不累计色偏，10 个 iconset 表示齐全 |
| A12 | 入口移动到桌面后复用同一实例；退出后从移动后的入口重开；缺少清单时入口不创建空实例 |
| A13 | 系统应用程序目录不可写时可改用户目录；重建失败旧入口保持可用；未知同名应用不被覆盖 |
| A14 | 识别旧 `launcher.json`（dock/ownsClone/color/version）、桌面与应用程序目录中的旧入口、旧副本与旧条目；首次登记不改配置；替换旧入口需显式确认并保留回退副本 |
| A17 | 外部写入者在规划后修改 `_meta.json` 时检测到 `externalChange` 且不覆盖；CC Switch 条目显示为外部且永不接管（真实 CC Switch 切换未做） |
| A19 | 原版更新、副本被删、副本自动更新、图标失效、回执越界均判定过期；入口拒绝静默启动，用户显式选择后以原版启动且仍用同一 B |
| A20 | 唯一虚构 Token 只出现在目标静态配置；计划、快照、错误、诊断报告中均不出现 |
| UI | XCUITest 新建官方实例与 Gateway 实例，预览与连接页不显示密钥 |

### 未验证（需要你在本机操作）

| 项目 | 原因与操作 |
|---|---|
| A16 应用内流式会话 | 当前环境没有辅助功能权限，无法在 Claude 窗口中输入。请在「Claude HostXium」窗口发送一条无敏感内容的消息，确认流式回复完成 |
| A15「完全退出两个 Claude」 | 原版 Claude（PID 48692）正承载当前会话，自动化不能退出它。请退出两个 Claude 后从 Finder 或 Spotlight 打开「Claude HostXium」，确认无需重新选择颜色、URL、鉴权或 Token |
| A17 真实 CC Switch | 需要在 CC Switch「设置 → 应用配置 → Claude Desktop」把目录改为 `~/Library/Application Support/Claude-HostXium`，自动化不修改 CC Switch 全局设置 |
| A19 真实 Claude 更新 | 本次未发生 Claude 更新 |
| 系统重启后启动入口 | 未重启系统 |
| 旧脚本真实数据迁移 | 本机没有 `ClaudeMacLaunchers` 与旧入口 |
| ⌘Tab 与不同系统图标外观 | 未单独截图 |
| Developer ID 签名、公证、下载后首次启动 | 本次使用本地签名 |
| Intel | 未验证 |

### 失败 / 已知限制

| 项目 | 说明 |
|---|---|
| 实验副本严格签名校验 | `codesign --verify --strict` 因 Finder 图标元数据（`Icon\r`）失败；普通校验、签名身份与 Gatekeeper 评估均通过，PrismDock 记录但不作为必需项 |
| 模型发现过滤 | 该 Claude 构建只接受可识别的模型 ID（替身网关返回 `pd-test-model-*` 时 `0 usable models` → `invalid_config`） |
| 本机生成入口的 Gatekeeper 评估 | ad-hoc 签名入口 `spctl` 评估为 rejected；本机生成无隔离属性，可直接打开 |
| 共享资源 | 多个实例仍共享 `~/.claude/`、Keychain 身份、`claude://` 回调与 `~/Library/Logs/Claude-3p` 日志目录 |

## 当前机器上的实机状态

- 实例：`HostXium`（UUID `2a02f757-…`），普通模式，受管网关已启用。
- 入口：`/Applications/Claude HostXium.app`。
- 第 0 阶段临时实例 `PDTest01`（B、T，其中 T 写入过测试 Token）、替身网关进程与临时凭据文件已全部清理。
