# RecyclerView 性能优化 Skill

帮你定位 AndroidX RecyclerView 列表卡顿，在保留原有功能和交互的前提下修改代码，并用真机数据验证效果。

## 安装到项目

将 [skill/SKILL.md](skill/SKILL.md) 复制到下表对应的文件夹，目录不存在时先创建。以下路径均相对于 Android 项目根目录。

| 工具 | 复制到 |
|---|---|
| Codex | `.agents/skills/recyclerview-performance/` |
| Claude Code | `.claude/skills/recyclerview-performance/` |
| Cursor | `.cursor/skills/recyclerview-performance/` |

## 使用

在项目中新开 Agent 会话，直接说明哪个页面卡顿即可。

| 工具 | 调用示例 |
|---|---|
| Codex | `$recyclerview-performance 帮我优化首页列表卡顿` |
| Claude Code | `/recyclerview-performance 帮我优化首页列表卡顿` |
| Cursor | 输入 `/`，选择 `recyclerview-performance`，再输入“帮我优化首页列表卡顿”。 |

如果只想排查原因，可以说“帮我检查首页列表卡顿，只分析”。只有源码时，AI 会指出可疑代码和复测方法，性能收益标为“待实测”。
