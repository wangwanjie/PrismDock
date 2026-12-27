<p align="center">
  <img src="Docs/assets/AppIcon.png" width="128" height="128" alt="PrismDock">
</p>

<h1 align="center">PrismDock</h1>

<p align="center"><b>一台 Mac，多个 Claude / ChatGPT。每个身份一个彩色图标，双击即开。</b></p>

<p align="center">
  <a href="https://github.com/wangwanjie/PrismDock/releases/latest"><img src="https://img.shields.io/github/v/release/wangwanjie/PrismDock?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=4f8cff" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/macOS-14.0%2B-1f2937" alt="macOS 14.0+">
  <img src="https://img.shields.io/badge/Apple%20%E8%8A%AF%E7%89%87-arm64-1f2937" alt="Apple 芯片">
  <img src="https://img.shields.io/badge/Swift-%E5%8E%9F%E7%94%9F-f05138" alt="Swift 原生">
  <img src="https://img.shields.io/badge/Developer%20ID-%E5%B7%B2%E5%85%AC%E8%AF%81-2fbf71" alt="已公证">
</p>

<p align="center">
  <a href="https://github.com/wangwanjie/PrismDock/releases/latest/download/PrismDock-arm64.dmg"><b>⬇️ 免费下载 DMG（约 4 MB，Apple 芯片）</b></a>
  &nbsp;·&nbsp; <a href="#快速开始">快速开始</a>
  &nbsp;·&nbsp; <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp; <a href="https://github.com/wangwanjie/PrismDock/issues">反馈</a>
</p>

<p align="center">
  <img src="Docs/assets/readme/demo.gif" width="860" alt="选择颜色创建 Claude Work，双击图标，与 Claude Personal 同时运行">
</p>

Dock 里一排一模一样的 Claude，哪个是公司的？PrismDock 为 Claude Desktop 与 ChatGPT 桌面版创建**独立实例**：每个实例是一个带专属颜色的 App（例如蓝色的 `Claude Work.app`），拥有自己的资料目录、登录状态和网关配置，可以与原版同时运行。配置一次，以后双击彩色图标就能打开。

- **原版零改动**：Claude / ChatGPT 的程序文件、签名和默认资料保持原样
- **密钥留在本机**：只写入仅当前用户可读的配置文件，预设密钥存钥匙串
- **安装放心**：Developer ID 签名并通过 Apple 公证，Swift 原生实现，运行时无需脚本或终端

## 为什么需要 PrismDock

<p align="center">
  <img src="Docs/assets/readme/pain-points.svg" width="860" alt="使用 PrismDock 前后对比">
</p>

典型用法：

- **工作与个人分开**：公司网关一个蓝色 Claude，个人订阅一个金色 Claude，两个窗口并排，各自的对话历史与登录互不影响。
- **对比多个网关或中转**：同一个问题同时发给不同 Base URL、不同模型，直接比较结果与速度。
- **让 Claude Desktop 跑 GPT 模型**：把 Sonnet / Opus / Fable / Haiku 档位映射到 OpenAI 兼容模型，继续使用 Claude Desktop 的界面、项目与 MCP。
- **ChatGPT 多账号**：每个 ChatGPT 实例使用独立资料目录与 `CODEX_HOME`，分别登录不同账号。

## 界面一览

<p align="center">
  <img src="Docs/assets/readme/main-window.png" width="820" alt="PrismDock 主窗口：侧栏列出蓝、金、绿、紫各色实例">
</p>

左侧栏集中管理全部内容：**原版**（只读查看位置、版本、签名与运行状态）、**实例**（颜色、网关、模型映射与运行状态一目了然）、**连接预设**，以及**发现的已有实例**（可一键接管旧脚本创建的实例）。

## 核心能力

### 🎨 彩色图标，一眼区分

<p align="center">
  <img src="Docs/assets/readme/icon-palette.png" width="860" alt="Claude 与 ChatGPT 的 7 种预设色图标">
</p>

图标从本机安装的原版图标实时着色生成：Claude 图标做色相替换，保留原有明暗与质感；ChatGPT 图标把浅色底板换成目标色、logo 转为白色。7 种预设色之外，还可以用取色器选任意颜色，或者拖入任意图片、任意 App 作为图标，并在裁剪面板里按 macOS 图标规范（留白、连续圆角）调整。

<p align="center">
  <img src="Docs/assets/readme/dock.png" width="860" alt="Dock 上同时运行原版 Claude、ChatGPT 与多个彩色实例">
</p>

入口图标默认就是彩色的；让**运行中**的 Dock 图标也换色是可选的实验功能，在实例的「外观与入口」中开启。开启后，PrismDock 会准备一份 APFS 染色副本（几乎不占额外空间），运行中的 Dock 图标同样是实例的颜色。把运行中的图标固定到 Dock 后，实例退出时这个位置换成同图标的占位入口，点击仍按本实例资料启动，Dock 上始终只有一个图标。

### 🧭 双击即开，原版零改动

<p align="center">
  <img src="Docs/assets/readme/how-it-works.svg" width="860" alt="入口 App 启动流程">
</p>

入口 App 内嵌原生启动器 PrismLauncher：读取实例清单、检查原版版本、已运行时只前置窗口，然后用该实例自己的资料目录启动 Claude。原版 Claude 的图标、`Info.plist`、可执行文件和签名始终保持原样，默认资料目录 `Claude/` 也从不写入，官方更新器照常工作。

原版升级后，下次从入口启动或打开 PrismDock 时会自动重建副本与入口图标；如果副本已被应用内更新器升级到更高版本，则直接沿用，避免版本回退。PrismDock 自身升级后也会自动刷新已安装的入口。

染色副本与原版共用同一个更新目录，副本自行更新会清掉原版已下载的更新包，因此从入口启动副本时会在该实例的配置中写入 `disableAutoUpdates`，由原版负责更新、副本跟随重建。关闭实验模式后自动恢复。选用 CC Switch 等外部条目的实例不会被改动，需要自行在该条目中添加此键。

### 🔀 Claude Desktop 使用 GPT 模型

<p align="center">
  <img src="Docs/assets/readme/model-bridge.svg" width="860" alt="本地转换代理把 Anthropic 请求转成 OpenAI 格式">
</p>

开启「经本地转换代理」并填写模型映射后，Sonnet / Opus / Fable / Haiku 每个档位都可以设定显示名与实际模型。代理把 Anthropic Messages 请求转换成 OpenAI Responses 或 Chat Completions 格式，流式响应原样回传。代理只监听 `127.0.0.1`，端口按实例单独分配，随实例启动、随实例退出。

### 🔐 网关与连接预设

- **Gateway 连接**：每个实例独立设置 Base URL、静态凭据（Bearer 或 X-API-Key）、模型自动发现或手动填写，并可附带启动代理。
- **密钥保护**：密钥只写入该实例自己的网关配置文件（权限 `0600`，仅当前用户可读），清单、日志和入口里都不出现。
- **连接预设**：把常用网关（地址、鉴权、模型或模型映射、启动代理）存成预设，密钥单独存入钥匙串。新建或编辑实例时「从预设填入」后仍可修改，也能把现有实例反向存为预设。编辑预设后，PrismDock 提示哪些实例仍在使用旧值，并支持一键同步；删除预设时实例保持原样。

### 🛟 稳妥可恢复

- **可恢复写入**：配置写入走事务日志，意外中断后下次启动自动完成或回滚。
- **接管已有实例**：自动发现旧脚本（`claude-mac.py`）创建的实例，原有配置与可用凭据原样保留。
- **入口修复**：入口损坏或被移动后一键重建。
- **诊断**：只读展示配置模式、所选条目、主机、版本与实际路径，排查问题时直接对照。

<details>
<summary><b>完整功能清单</b></summary>

| 能力 | 说明 |
|---|---|
| 多实例入口 | 为每个实例生成独立的 `Claude <名称>.app`，图标按所选颜色着色，Finder、Spotlight、Dock 里一眼区分 |
| 颜色与图标 | 7 种预设色与取色器任意颜色；也可以选择图片或任意应用作为自定义图标（支持拖放与裁剪） |
| 独立数据目录 | 每个实例使用自己的资料目录与 Gateway 配置，与原版 Claude 并行运行 |
| Gateway 连接 | 独立 Base URL、静态凭据（Bearer 或 X-API-Key）、模型自动发现或手填；密钥只写入该实例自己的网关配置文件（权限 0600） |
| ChatGPT 多开 | 独立资料目录与 `CODEX_HOME`，可分别登录不同账号，也可配置网关登录 |
| Claude 用 GPT 模型 | Sonnet / Opus / Fable / Haiku 各档位映射到 OpenAI 兼容模型，本地转换代理随实例启停 |
| 代理设置 | 实例启动时可附带代理参数 |
| 连接预设 | 常用 Claude / ChatGPT 网关存为预设，密钥存钥匙串；从预设填入、从实例存为预设、旧值提示与一键同步 |
| Dock 图标换色（实验） | APFS 染色副本让运行中的 Dock 图标同样换色；固定到 Dock 后始终只有一个图标 |
| 接管已有实例 | 发现旧脚本创建的实例并接管，保留原有配置 |
| 跟随原版更新 | 原版升级后自动重建副本与入口图标；副本已是更高版本时直接沿用 |
| 入口修复 | 入口损坏或被移动后一键重建；PrismDock 升级后自动刷新已安装入口 |
| 诊断 | 只读展示配置模式、所选条目、主机、版本与实际路径 |
| 可恢复写入 | 事务日志保障写入，中断后自动完成或回滚 |

</details>

## 下载

从 [Releases](https://github.com/wangwanjie/PrismDock/releases/latest) 下载最新的 DMG，拖入「应用程序」即可。安装包经 Developer ID 签名并通过 Apple 公证。

| 文件 | 适用 |
|---|---|
| [PrismDock-arm64.dmg](https://github.com/wangwanjie/PrismDock/releases/latest/download/PrismDock-arm64.dmg) | Apple 芯片（M 系列），macOS 14.0 及以上 |

每个 Release 附带 `SHA256SUMS.txt`，可用 `shasum -a 256 -c SHA256SUMS.txt` 校验。

## 快速开始

<p align="center">
  <img src="Docs/assets/readme/new-instance.png" width="620" alt="新建实例：选择颜色与安装位置">
</p>

1. 打开 PrismDock，点击「新建实例…」（⌘N）。
2. 选择 Claude 或 ChatGPT，填写名称（字母、数字、下划线或连字符，如 `Work`）、选择颜色，按需配置 Gateway 地址、鉴权方式与模型，或直接「从预设填入」。Claude 使用 GPT 模型时开启「经本地转换代理」并填写模型映射。
3. 选择安装位置（优先 `/Applications`，无权限时用 `~/Applications`），创建并启动。
4. 之后直接双击 `Claude <名称>.app`，PrismDock 本身可以保持关闭。

## 自动更新

PrismDock 内置 [Sparkle](https://sparkle-project.org) 自动更新：启动后在后台检查新版本，也可以从菜单「PrismDock › 检查更新…」手动检查。更新包经 EdDSA 签名校验，更新源为本仓库 `main` 分支上的 [appcast.xml](appcast.xml)，安装包托管在 GitHub Releases。

## 文档

- [构建与测试](Docs/Build.md)
- [迁移与回退](Docs/Migration.md)
- [实机兼容记录](Docs/Compatibility.md)

## 系统要求

- macOS 14.0 及以上，Apple 芯片
- 已安装 Claude Desktop 或 ChatGPT 桌面版

## 常见问题

**会影响我正在用的 Claude / ChatGPT 吗？**
原版的程序文件、签名和默认资料目录都保持原样，官方更新照常工作。

**各实例之间完全隔离吗？**
对话、登录状态与网关配置各自独立。多个实例仍可能共享 `~/.claude/`、钥匙串身份、系统网络与 `claude://` 回调。首次官方登录时，建议先退出其他 Claude 实例，避免登录回调被别的实例接收。

**使用 GPT 模型需要准备什么？**
需要你自己的 OpenAI 兼容网关地址与密钥，PrismDock 只提供本地协议转换。

**支持 Intel Mac 吗？**
当前只提供 Apple 芯片版本。

---

PrismDock 是独立的第三方工具，与 Anthropic、OpenAI 无关联。Claude 与 ChatGPT 是其各自所有者的商标。账号与服务的使用请遵守对应平台的条款。
