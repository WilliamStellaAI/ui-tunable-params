# install/cursor

这里**不是**「本项目只支持 Cursor」。

`rules/ui-tunable-params.md` 是跨工具语义源。Cursor 额外需要带 YAML frontmatter 的 `.mdc`（`description` / `globs` / `alwaysApply`），故预生成 `ui-tunable-params.mdc`。

| 路径 | 谁用 |
|------|------|
| `rules/ui-tunable-params.md` | 各工具语义源 |
| `install/cursor/ui-tunable-params.mdc` | 仅 Cursor |

改规则：先改 `rules/ui-tunable-params.md`，再同步本目录 `.mdc` 正文（保留 frontmatter）。
