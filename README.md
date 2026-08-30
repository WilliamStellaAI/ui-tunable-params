# ui-tunable-params

把 UI 样式收成 **可搜索的调参旋钮**，让产品/开发只改常量 + Reload 就能验收，而不是反复口头让 Agent「再高 2px」。

安装器负责把同一条 rule 写到各 Coding Agent 的约定目录，省掉手工复制。

## 一句话安装（推荐）

对当前 Agent 说：

> 安装 ui-tunable-params（https://github.com/WilliamStellaAI/ui-tunable-params）

装完后新开一轮会话。Agent 按下方「各工具写入位置」拷贝 rule（或跑 `node cli/install.mjs`），不要让用户手工找目录。

## 解决什么问题

| 常见翻车 | 有这条规则之后 |
|---|---|
| 间距/字号散落在 `StyleSheet.create` 魔法数字里 | 顶部 `LAYOUT` / `GLASS` 等命名对象，带 `【调参】` |
| Agent 改完只说「Reload 看」 | 交付附带「参数 \| 当前值 \| 作用」清单 + 文件路径 |
| 想单独调模糊，却被屏高比例写死牵连 | 每个旋钮独立；比例若保留也要暴露系数 |

## 反例 → 正例

**反例（魔法数字埋进样式）：**

```tsx
const styles = StyleSheet.create({
  header: {
    height: 56,
    paddingHorizontal: 16,
    backgroundColor: "rgba(255,255,255,0.16)",
  },
  title: { fontSize: 17, opacity: 0.9 },
});
```

**正例（旋钮三件套：名 / 值 / 中文说明）：**

```tsx
/** 【调参】顶栏 */
const HEADER = {
  /** 顶栏高度；含状态区时再加 safe inset */
  height: 56,
  /** 左右内边距 */
  paddingX: 16,
  /** 叠色；过高会盖死透光 */
  overlayColor: "rgba(255,255,255,0.16)",
} as const;

/** 【调参】标题 */
const TITLE = {
  /** 字号 */
  fontSize: 17,
  /** 不透明度；过低发灰 */
  opacity: 0.9,
} as const;

const styles = StyleSheet.create({
  header: {
    height: HEADER.height,
    paddingHorizontal: HEADER.paddingX,
    backgroundColor: HEADER.overlayColor,
  },
  title: { fontSize: TITLE.fontSize, opacity: TITLE.opacity },
});
```

交付时应附清单，例如：

| 参数 | 当前值 | 作用 | 文件 |
|---|---|---|---|
| `HEADER.overlayColor` | `rgba(…,0.16)` | 顶栏叠色；过高盖死透光 | `app/home.tsx` |
| `TITLE.fontSize` | `17` | 标题字号 | `app/home.tsx` |

## 目录结构

```
rules/ui-tunable-params.md
install/cursor/ui-tunable-params.mdc
cli/install.mjs
```

为何有 `install/cursor/`：只有 Cursor 需要带 `globs` / `alwaysApply` 的 `.mdc`。见 [`install/cursor/README.md`](./install/cursor/README.md)。

## 各工具写入位置

| 工具 | 用户级 rule |
|------|-------------|
| Cursor | `~/.cursor/rules/ui-tunable-params.mdc` |
| Codex | `~/.codex/AGENTS.md`（`<!-- ui-tunable-params:* -->` 标记块） |
| Trae | `~/.trae/user_rules/ui-tunable-params.md` |
| CodeBuddy | `~/.codebuddy/rules/ui-tunable-params.md` |
| WorkBuddy | `~/.workbuddy/rules/ui-tunable-params.md` |

项目级：写入项目下的 `.cursor` / `AGENTS.md` / `.trae` / `.codebuddy` / `.workbuddy`。

源文件：非 Cursor 用 `rules/ui-tunable-params.md`；Cursor 用 `install/cursor/ui-tunable-params.mdc`。

## 可选：终端安装

```bash
git clone https://github.com/WilliamStellaAI/ui-tunable-params.git
cd ui-tunable-params
node cli/install.mjs --tool workbuddy   # 或 cursor / codex / trae / codebuddy / all
```

仅安装这一条 rule。Cursor 可按项目收窄 `.mdc` 里的 `globs`（例如 `mobile/**/*.{tsx,ts}`）。

## License

[MIT](./LICENSE)
