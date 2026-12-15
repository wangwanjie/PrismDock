# 迁移与回退说明

## 从旧脚本（claude-mac.py）接管

1. 打开 PrismDock。侧栏「发现的已有实例」列出：`~/Library/Application Support/ClaudeMacLaunchers/<标识>/launcher.json`、`Claude-<标识>` 资料目录，以及应用程序目录、用户应用程序目录、桌面中带 `ClaudeMacProfile` 或 `local.claudemac.profile.` 前缀的旧入口。
2. 选中候选 →「接管已有实例」。颜色默认取旧 `launcher.json` 的 `color`。
3. 默认只登记并生成新入口：不重写 Claude 配置、不读出密钥、不复制 Cookie 或登录数据。旧入口与旧副本保持原位。
4. 「由 PrismDock 管理旧脚本网关条目」默认关闭。仅在确认条目 `12be74a1-…` 属于此实例时开启；CC Switch 条目 `00000000-0000-4000-8000-000000157210` 永远不接管。
5. 新入口目标位置已有旧脚本入口时，必须勾选「替换该位置的旧脚本入口」。旧入口先移到 `~/Library/Application Support/PrismDock/Profiles/<UUID>/Backups/legacy-*.app` 保留回退。未知同名应用一律不覆盖。
6. 原生入口验证完成前请保留旧脚本、旧副本和旧配置，不要同时用两套工具写同一实例。新旧入口并存时请把新入口重新固定到 Dock。

## 回退

| 场景 | 操作 |
|---|---|
| 不再使用 PrismDock 管理某实例 | 详情 →「解除管理」：入口移至废纸篓，实验副本移除，清单删除；保留 B、T、连接配置与密钥 |
| 同时移除受管网关 | 解除管理时选择「先移除受管网关」：先切回 1p、清除本条 appliedId 与索引，再删除条目文件 |
| 恢复旧脚本入口 | 从 `Profiles/<UUID>/Backups/legacy-*.app` 拖回原位置（解除管理时 Backups 会被移到废纸篓，可从废纸篓恢复） |
| 入口重建失败 | 原入口保持可用；替换成功前旧入口位于暂存目录，失败时自动换回 |
| 配置写入中断 | 下次打开 PrismDock 自动检查 `PrismDock/Transactions`：全部已提交则完成，否则用钥匙串中的临时密钥解密前镜像回滚；遇到第三方版本时停在「需要手动恢复」，不会覆盖 |
| 实验模式出问题 | 「外观与入口 → 切回普通模式」：先切换模式，再只移走有回执的副本；B、T、选择和密钥保持不变 |

## 删除的含义

PrismDock 只移除本产品拥有的活动文件和引用。系统快照、Time Machine 备份、网关端密钥及 Claude 自管的安全存储不在清理范围。需要撤销访问时请在网关端撤销密钥。
