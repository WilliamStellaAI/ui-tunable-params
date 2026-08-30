# ui-tunable-params

把 UI 样式收成 **可搜索的调参旋钮**，让产品/开发只改常量 + Reload 就能验收，而不是反复口头让 Agent「再高 2px」。

**推荐装进具体前端/UI 项目**（项目级），不要装成用户全局规则——避免纯逻辑会话每轮背 context 税，也方便按仓库收窄 `globs`。

## 一句话安装（推荐 · 项目级）

在**目标项目**的 Agent 会话里说：

> 安装 ui-tunable-params 到当前项目（https://github.com/WilliamStellaAI/ui-tunable-params）

装完后新开一轮会话。Agent 应按下方「项目级写入位置」拷贝 rule（或 `node cli/install.mjs --tool <name>`；**默认即 project**），不要默认写到 `~/` 用户目录。

## 解决什么问题

| 常见翻车 | 有这条规则之后 |
|---|---|
| 间距/字号散落在 `StyleSheet.create` 魔法数字里 | 顶部命名对象 + `【调参】`，可搜索 |
| Agent 改完只说「Reload 看」 | 交付附带「参数 \| 当前值 \| 作用」+ 路径 |
| 调模糊却牵动高度 | 旋钮独立；比例也要暴露系数 |
| 已有 token 仍每屏另起一套常量 | 先 token，例外才开旋钮 |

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

为何有 `install/cursor/`：只有 Cursor 需要带 `globs` / `alwaysApply: false` 的 `.mdc`。见 [`install/cursor/README.md`](./install/cursor/README.md)。

## 项目级写入位置（默认）

| 工具 | 项目级 rule |
|------|-------------|
| Cursor | `<项目>/.cursor/rules/ui-tunable-params.mdc` |
| Codex | `<项目>/AGENTS.md`（`<!-- ui-tunable-params:* -->` 标记块） |
| Trae | `<项目>/.trae/rules/ui-tunable-params.md` |
| CodeBuddy | `<项目>/.codebuddy/rules/ui-tunable-params.md` |
| WorkBuddy | `<项目>/.workbuddy/rules/ui-tunable-params.md` |

源文件：非 Cursor 用 `rules/ui-tunable-params.md`；Cursor 用 `install/cursor/ui-tunable-params.mdc`。装完后按仓库收窄 Cursor `globs`（如 `mobile/**/*.{tsx,ts}`）。

用户级（`~/.cursor` 等）仅在明确需要跨仓统一时使用：`node cli/install.mjs --tool <name> --scope user`。

## 可选：终端安装

在**目标项目根目录**执行：

```bash
git clone https://github.com/WilliamStellaAI/ui-tunable-params.git /tmp/ui-tunable-params
node /tmp/ui-tunable-params/cli/install.mjs --tool workbuddy
# 默认 --scope project；写入当前工作目录
# 或: --tool cursor|codex|trae|codebuddy|all
```

## 局限（读完再装）

- Cursor 侧靠 `globs` + `alwaysApply: false` 控税；其它工具若把 rule 当常驻注入，更应坚持**项目级**、只装进有 UI 的仓。
- 与已有 design token 并存时，以 token 为准，旋钮只做例外——否则两套口径对打。
- 旋钮过多会伤可读性；成熟团队应收进 token，本规则当「纠偏辅助轮」。
- 「改常量 + Reload」依赖热更新；无热更时仍保留旋钮与参数表，观感收益有限。

## License

[MIT](./LICENSE)
