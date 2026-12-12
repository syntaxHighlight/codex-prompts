## 使用方式

本仓库通过 [Rulesync](https://github.com/dyoshikawa/rulesync) 统一管理全局规则（`rules`）、子代理（`subagents`）与按需技能（`skills`），不再依赖固定安装路径。

本仓库的技能放在 `.rulesync/skills/`。Rulesync 按分类从 [Gnosis](https://github.com/syntaxHighlight/gnosis) 拉取技能到 `.rulesync/skills/.curated/`，由 `rulesync.lock` 锁定版本。不要再用 Skills CLI 全局安装同名技能，以免软链接阻止生成。

在仓库根目录执行以下命令同步到各目标工具的全局配置目录：

```bash
rulesync install --frozen    # 首次使用或锁文件变动后恢复 Gnosis
rulesync generate --dry-run  # 预览将要写入的文件
rulesync generate            # 正式生成
```

更新 Gnosis 时运行 `rulesync install --update && rulesync generate --features skills`，并将更新后的 `rulesync.lock` 纳入版本管理。

`delete: true` 会清理目标目录中未由本仓库或 Gnosis 生成的全局技能，也会清理各目标 `agents/` 目录中的非受管文件。生成前请确保 Gnosis 已安装，否则已有的 Gnosis 技能可能被删除。
