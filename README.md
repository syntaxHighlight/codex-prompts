## 使用方式

本仓库通过 [Rulesync](https://github.com/dyoshikawa/rulesync) 统一管理全局规则（`rules`）、子代理（`subagents`）与按需技能（`skills`），不再依赖固定安装路径。

本仓库的技能放在 `.rulesync/skills/`。Rulesync 按分类从 [Gnosis](https://github.com/syntaxHighlight/gnosis) 拉取技能到 `.rulesync/skills/.curated/`。不要再用 Skills CLI 全局安装同名技能，以免软链接阻止生成。

首次安装和日常同步都在仓库根目录运行以下命令，拉取 Gnosis 的 `main` 分支最新版本并生成各工具的全局配置。

```bash
rulesync install --update && rulesync generate
```

如需先预览，在上述命令末尾加上 `--dry-run`。确认后运行 `rulesync generate`。

`delete: true` 会清理目标目录中未由本仓库或 Gnosis 生成的全局技能，也会清理各目标 `agents/` 目录中的非受管文件。生成前请确保 Gnosis 已安装，否则已有的 Gnosis 技能可能被删除。
