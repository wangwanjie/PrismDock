# 第 0 阶段实机验证记录

日期：2026-12-15　环境：macOS 27.2.1 (26B131) / arm64 / Xcode 27.1 / Swift 6.4　Claude 19.9903.1（build 19.9903.1，Bundle ID `com.anthropic.claudefordesktop`）

测试标识：`PDTest01`。B=`~/Library/Application Support/Claude-PDTest01`，T=`~/Library/Application Support/Claude-PDTest01-3p`。测试前 B、T、入口和旧状态均不存在。

| 项目 | 操作 | 观察结果 | 结论 |
|---|---|---|---|
| 进程 | 默认 Claude 运行中（PID 48692，无参数），用 `NSWorkspace.openApplication` + `createsNewApplicationInstance=true` + `--user-data-dir=<B>` 启动 | 新 PID 48821，`ps` 显示单个参数 `--user-data-dir=/Users/<user>/Library/Application Support/Claude-PDTest01`，两个主进程并存 | 通过 |
| 目录 | 首次启动后检查 | Claude 在 B 中创建全部数据；默认 `Claude/claude_desktop_config.json` 与 `Claude-3p/configLibrary/_meta.json` mtime 保持 2026-11-04 | 通过 |
| 3P 目录规则 | B 写 `deploymentMode=3p`，在 T/configLibrary 写受管条目 | Claude 读取 `Claude-PDTest01-3p`（日志：local-agent-mode-sessions 路径位于 T），`inference apiHost` 指向测试条目 | 通过（T = B + `-3p`） |
| 网关（本机替身） | `Tools/MockGateway` 监听 127.0.0.1:18765，bearer | 收到 `GET /v1/models`、`POST /v1/messages`，`auth=bearer authOK=true`。ConfigHealth `healthy`，模型选择器显示发现的模型 | 通过 |
| 模型发现过滤 | 替身返回 `pd-test-model-*` | 日志 `returned 0 usable models`，ConfigHealth `invalid_config` | 已知限制：该构建只接受 `claude-` 前缀等可识别 ID |
| 网关（真实 HostXium 测试网关） | 条目改为 `https://hostxium-t.thevast.uk` + 用户提供的测试 Token | `Model discovery: 14 found`，ConfigHealth `healthy` | 通过（流式会话需人工发送一条消息，见 Compatibility.md） |
| APFS 副本 | `clonefile(/Applications/Claude.app, AS/PrismDock-phase0/…)` | 返回 0，同卷克隆 | 通过 |
| 副本换色签名 | `NSWorkspace.setIcon` 于副本根 | `codesign --verify` accepted；`codesign --verify --strict` 失败（`Icon\r` detritus）；`spctl -a` accepted（Notarized Developer ID, Anthropic PBC） | 部分：严格校验不通过 |
| 运行中 Dock 图标 | 从副本以 `--user-data-dir=<B>` 启动 | Dock 中出现染色图标，原版保持原色 | 通过 |
| 自动化输入 | System Events keystroke | 当前环境无辅助功能权限（-25211） | 未验证：流式会话需人工操作 |
