# PrismDock 构建、测试与运行说明

## 环境

- macOS 14.0 及以上（实测 macOS 27.2.1 / Apple Silicon）
- Xcode 27.1 / Swift 6.4，Swift 6 语言模式 + 严格并发检查
- XcodeGen（仅在修改 `project.yml` 后重新生成工程时需要）

## 工程结构

| 路径 | 说明 |
|---|---|
| `project.yml` | XcodeGen 工程定义，`PrismDock.xcodeproj` 由它生成 |
| `PrismDock/` | 管理器：SwiftUI 生命周期、`AppModel`（`@MainActor @Observable`）、各功能视图 |
| `PrismLauncher/` | 入口模板：读取自身 UUID，调用共享 `openOrActivate` 后退出，`LSUIElement = YES`；以 `--prism-bridge <UUID>` 运行时作为本地转换代理常驻，实例退出后结束 |
| `Packages/PrismCore/Sources/ProfileCore` | 标识校验、路径策略、清单、错误枚举、文件锁、安全文件 I/O、事务日志模型、OSLog |
| `Packages/PrismCore/Sources/ClaudeRuntime` | Claude 定位与签名检查、argv 读取、进程匹配、启动/激活/退出、副本过期判定 |
| `Packages/PrismCore/Sources/PrismBridge` | 本地转换代理：Anthropic Messages ↔ OpenAI Responses / Chat Completions，模型档位映射 |
| `Packages/PrismCore/Sources/ProfileManagement` | 保序 JSON、网关校验、Desktop 配置服务、事务引擎、图标着色、入口安装、APFS 副本、迁移扫描、编排 |
| `Tools/FakeClaude` | 仅测试使用的假 Claude 主进程（自绘图标） |
| `Tools/MockGateway` | 仅测试使用的本机 Anthropic Messages 兼容网关，只记录方法/路径/鉴权方式/模型 |
| `PrismDockTests` | 无宿主 XCTest：真实 LaunchServices 调起入口与假 Claude |
| `PrismDockUITests` | XCUITest：临时根目录中的新建流程 |
| `RealMachineUITests` | 实机验收（单独的 `PrismDockRealMachine` scheme，不在默认测试中） |

主应用构建时嵌入 `Contents/Helpers/PrismLauncher.app`。共享代码静态链接，入口只依赖系统库（`otool -L` 已核对）。

## 构建与回归

```bash
xcodegen generate
xcodebuild -list -project PrismDock.xcodeproj
xcodebuild -project PrismDock.xcodeproj -scheme PrismDock -configuration Debug -destination 'platform=macOS' -derivedDataPath build/DerivedData build
xcodebuild -project PrismDock.xcodeproj -scheme PrismDock -destination 'platform=macOS' -derivedDataPath build/DerivedData test
xcodebuild -project PrismDock.xcodeproj -scheme PrismDock -configuration Release -destination 'platform=macOS' -derivedDataPath build/DerivedData build
```

只跑共享核心的快速回归：

```bash
cd Packages/PrismCore && swift test
```

默认 `test` 动作包含四个包测试 target、`PrismDockTests` 与 `PrismDockUITests`。全部测试使用临时根目录（`/private/tmp/prismdock-*` 或系统临时目录），不会读写真实 Claude、HostXium 或 CC Switch 配置。

## 实机验收（显式运行）

实机测试会在当前用户真实环境中创建、修改实例，只在确认后手动运行。凭据只通过运行时环境变量传入：

```bash
TEST_RUNNER_PD_REAL_APP="$PWD/build/DerivedData/Build/Products/Release/PrismDock.app" \
TEST_RUNNER_PD_REAL_URL="https://hostxium-t.thevast.uk" \
TEST_RUNNER_PD_REAL_TOKEN="<在本机填写>" \
xcodebuild -project PrismDock.xcodeproj -scheme PrismDockRealMachine -destination 'platform=macOS' -derivedDataPath build/DerivedData test -only-testing:RealMachineUITests/HostXiumRealMachineTests
```

其余实机用例：`ExperimentalRealMachineTests`（开启/重建副本）、`DisableExperimentalRealMachineTests`（切回普通模式）、`ConnectionRealMachineTests`（运行中切回官方 → 请求退出并保存 → 再次启用）。

## 签名与发布

- 默认 `CODE_SIGN_IDENTITY = "-"`（本地签名），启用 Hardened Runtime，关闭 App Sandbox。
- 正式分发改为 Developer ID：在 `project.yml` 中设置 `CODE_SIGN_IDENTITY: "Developer ID Application"`、`DEVELOPMENT_TEAM: <团队 ID>`，重新生成工程后归档、公证。主应用通过公证不会让本机生成的入口获得同等身份；入口在本机以 ad-hoc 签名（`codesign --force --sign -` 后 `--verify --strict`），`spctl` 对其评估为 rejected，但本机生成的文件没有隔离属性，可直接打开。下载分发后的首次启动需要单独验证。
- 一键打包并公证：`Scripts/build_dmg.sh`。它用命令行参数覆盖签名设置（Manual + Developer ID），无需修改 `project.yml`。流程为 archive → 导出 Developer ID App → 校验架构与内嵌 `PrismLauncher.app` 的签名 → 调用全局 `create_pretty_dmg.sh` 制作带背景图的 DMG 并签名 → `notarytool` 公证 → `stapler` 装订 → `spctl` 校验。产物为 `dist/PrismDock-<版本>-arm64.dmg`，中间产物在 `build/release`。

  ```bash
  # 首次使用：把公证凭据存入钥匙串
  xcrun notarytool store-credentials vanjay_mac_stapler --apple-id <Apple ID> --team-id X6B6C6U6QV --password <App 专用密码>

  Scripts/build_dmg.sh                    # 构建 + 公证
  Scripts/build_dmg.sh --skip-notarize    # 仅签名并制作 DMG，用于本机验证
  ```

  其他选项：`--profile`（钥匙串凭据名，默认取 `NOTARY_PROFILE`，再默认 `vanjay_mac_stapler`）、`--identity`、`--team`。也可用 `APPLE_ID` / `APPLE_APP_PASSWORD` 环境变量代替钥匙串凭据。依赖 `/usr/local/bin/create_pretty_dmg.sh`。版本号取自 `project.yml` 中主应用的 `CFBundleShortVersionString`，发版前先更新并重新生成工程。
- 自动更新：集成 Sparkle（`project.yml` 的 `Sparkle` 包）。`SUFeedURL` 指向 GitHub 发布仓库 `wangwanjie/PrismDock` 的 `appcast.xml`，`SUPublicEDKey` 为 EdDSA 公钥，对应私钥在登录钥匙串的账户 `cn.vanjay.PrismDock.sparkle`（`generate_keys --account cn.vanjay.PrismDock.sparkle` 生成，Sparkle 工具在 `build/DerivedData/SourcePackages/artifacts/sparkle/Sparkle/bin`）。菜单「检查更新…」手动检查，启动后后台自动检查。
- 发版流程：
  1. 修改 `project.yml` 的 `MARKETING_VERSION` 与 `CURRENT_PROJECT_VERSION`（构建号每次递增，Sparkle 按它比较新旧），`xcodegen generate`
  2. 编写 `ReleaseNotes/v<版本>.md`
  3. `Scripts/build_dmg.sh` 构建并公证 DMG
  4. 首次需 `git clone https://github.com/wangwanjie/PrismDock.git Distribution`（发布仓库，已在 `.gitignore` 中忽略）
  5. `Scripts/publish_github_release.sh`：同步 README 与文档、推 tag、创建 GitHub Release 并上传 DMG、生成并推送 `appcast.xml`（`--draft` / `--prerelease` 不更新正式 feed）
- Release 产物不包含任何 `PRISMDOCK_TEST_*` 测试覆盖代码（已用 `strings` 核对）。

## Debug 测试钩子

Debug 构建的管理器与入口读取 `PRISMDOCK_TEST_ROOT`、`PRISMDOCK_TEST_CLAUDE_BUNDLE_ID`、`PRISMDOCK_TEST_SEED_FAKE_CLAUDE`，把文件根与假 Claude 隔离到临时目录。Release 构建中这些代码被 `#if DEBUG` 排除。
