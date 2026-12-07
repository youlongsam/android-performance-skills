# Android 性能优化 Skills

适用于 Codex、Claude Code 和 Cursor。安装需要 Node.js 22.20 或更高版本。[安装工具说明](https://github.com/vercel-labs/skills#install-a-skill)

## RecyclerView 性能优化

帮你分析和优化 AndroidX RecyclerView 列表性能。列表出现卡顿时，可以用它定位原因。即使列表已经很流畅，也可以用它检查是否有多余的刷新或重复绑定。

### 安装

在 Android 项目根目录运行以下命令，按提示选择你使用的工具。

```bash
npx skills add youlongsam/android-performance-skills --skill recyclerview-performance
```

### 使用

在项目中新开一个 AI 会话，把下面的“首页列表”换成你想分析或优化的列表。

| 用途 | 提问示例 |
|---|---|
| 分析列表性能 | 用 `recyclerview-performance` 帮我分析首页列表 |
| 优化列表性能 | 用 `recyclerview-performance` 帮我优化首页列表 |

**分析**只读代码，给出结论和建议。**优化**会先分析，找到值得改的地方再修改代码，并验证原有功能和交互。有真机数据时，还会对比改前改后的性能。
