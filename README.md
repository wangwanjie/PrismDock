<p align="center">
  <img src="Docs/assets/AppIcon.png" width="128" height="128" alt="PrismDock">
</p>

<h1 align="center">PrismDock</h1>

<p align="center">为 Claude Desktop 与 ChatGPT 桌面版创建带彩色图标的独立实例入口（macOS）</p>

配置一次后，双击「应用程序」里的 `Claude <名称>.app` 即可打开对应实例。原版 Claude / ChatGPT 可同时运行，重复双击只会前置已有窗口。全部使用 macOS 原生技术（SwiftUI、AppKit、Foundation、Security、CryptoKit），运行时无需 Python、AppleScript、Xcode 或后台服务。

## 下载

从 [Releases](https://github.com/wangwanjie/PrismDock/releases/latest) 下载最新的 DMG，拖入「应用程序」即可。安装包经 Developer ID 签名并通过 Apple 公证。

| 文件 | 适用 |
|---|---|
| [PrismDock-arm64.dmg](https://github.com/wangwanjie/PrismDock/releases/latest/download/PrismDock-arm64.dmg) | Apple 芯片（M 系列），macOS 14.0 及以上 |

每个 Release 附带 `SHA256SUMS.txt`，可用 `shasum -a 256 -c SHA256SUMS.txt` 校验。

## 自动更新

PrismDock 内置 [Sparkle](https://sparkle-project.org) 自动更新：启动后在后台检查新版本，也可以从菜单「PrismDock › 检查更新…」手动检查。更新包经 EdDSA 签名校验，更新源为本仓库 `main` 分支上的 [appcast.xml](appcast.xml)，安装包托管在 GitHub Releases。

## 功能

| 能力 | 说明 |
|---|---|
| 多实例入口 | 为每个实例生成独立的 `Claude <名称>.app`，图标按所选颜色着色，Finder、Spotlight、Dock 里一眼区分 |
| 颜色与图标 | 7 种预设色之外可用取色器选任意颜色；也可以选择图片或任意应用作为自定义图标（支持拖放） |
| 独立数据目录 | 每个实例使用自己的资料目录与 Gateway 配置，与原版 Claude 并行运行 |
| Gateway 连接 | 独立 Base URL、静态凭据（Bearer 或 X-API-Key）、模型自动发现或手填；密钥只写入该实例自己的网关配置文件（权限 0600，仅当前用户可读），不进入清单、日志或入口 |
| ChatGPT 多开 | 为 ChatGPT 桌面版创建独立实例：独立资料目录与 `CODEX_HOME`，可分别登录不同账号，也可配置网关登录 |
| Claude 用 GPT 模型 | 模型映射：Sonnet / Opus / Fable / Haiku 各档位填写显示名与实际模型，本地转换代理把请求转成 OpenAI Responses / Chat 格式；代理随实例启动、随实例退出 |
| 代理设置 | 实例启动时可附带代理参数 |
| 连接预设 | 事先保存常用的 Claude / ChatGPT 网关（地址、鉴权、模型或模型映射、启动代理），密钥单独存入钥匙串；新建或编辑实例时「从预设填入」后仍可修改，也能把现有实例存为预设。编辑预设后只提示「有实例使用旧值」并可一键同步，不会自动改写；删除预设不影响实例，转换代理端口仍按实例单独分配 |
| Dock 图标换色 | 可选 APFS 副本，启动前自动准备染色副本，运行中的 Dock 图标同样换色；运行中的图标可直接固定到 Dock：实例退出后副本位置换成同图标的占位入口，从 Dock 点击按本实例资料启动，始终只有一个图标 |
| 接管已有实例 | 发现旧脚本（`claude-mac.py`）创建的实例并接管，不覆盖原有配置 |
| 跟随原版更新 | 原版 Claude / ChatGPT 升级后，下次从入口启动或打开 PrismDock 时自动重建副本与入口图标；副本被应用内更新器升级到更高版本时直接沿用，不回退版本 |
| 入口修复 | 入口损坏或被移动后一键重建；PrismDock 升级后自动刷新已安装入口 |
| 诊断 | 只读展示配置模式、所选条目、主机、版本与实际路径 |
| 可恢复写入 | 配置写入走事务日志，中断后下次启动自动完成或回滚 |

## 快速开始

1. 打开 PrismDock，点击「新建实例…」（⌘N）。
2. 选择 Claude 或 ChatGPT，填写名称、选择颜色，按需配置 Gateway 地址、鉴权方式与模型（Claude 使用 GPT 模型时开启「经本地转换代理」并填写模型映射）。
3. 选择安装位置（优先 `/Applications`，无权限时用 `~/Applications`），创建并启动。
4. 之后直接双击 `Claude <名称>.app`，无需再打开 PrismDock。

## 文档

- [构建与测试](Docs/Build.md)
- [迁移与回退](Docs/Migration.md)
- [实机兼容记录](Docs/Compatibility.md)

## 系统要求

- macOS 14.0 及以上，Apple 芯片
- 已安装 Claude Desktop 或 ChatGPT 桌面版
