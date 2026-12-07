## 使用方式

本仓库通过 [Rulesync](https://github.com/dyoshikawa/rulesync) 统一管理全局规则（`rules`）、子代理（`subagents`）与按需技能（`skills`），不再依赖固定安装路径。

在仓库根目录执行以下命令同步到各目标工具的全局配置目录：

```bash
rulesync generate --dry-run  # 预览将要写入的文件
rulesync generate            # 正式生成
```

`rulesync.jsonc` 已启用 `preserveUnownedSkills: true`，同步时不会删除目标目录中由其他来源维护的既有技能（但 `delete: true` 仍会清理各目标 `agents/` 目录中的非受管文件）。如果后续从 `.rulesync/skills/` 删除了本仓库管理的某个技能，需要手动清理对应目标目录中的副本（`~/.claude/skills/`、`~/.agents/skills/`、`~/.gemini/config/skills/`、`~/.gemini/antigravity-cli/skills/`）。
