---
name: recyclerview-performance
description: 分析和优化 AndroidX RecyclerView 列表性能。可排查首屏加载、滚动或局部刷新时的卡顿，也可主动检查重复绑定、多余刷新等开销。分析时只读代码并给出建议。优化时针对有证据的问题修改代码，验证原有功能和交互，并在有真机数据时对比改前改后的性能。
license: MIT
---

# RecyclerView 性能优化

适用于 AndroidX RecyclerView，包括使用 ViewBinding、第三方 Adapter 基类、网格、嵌套横排的 Java 或 Kotlin 项目。先确认屏幕实际使用的列表和 AndroidX 版本。只拿到代码也能做审查；要判断是否更流畅，需要目标设备上的前后记录。

## 铁律：优化必须保留原有需求和业务逻辑

**只改有证据表明多余或昂贵的工作。** 改动前，针对这次操作写清楚原来必须发生什么，包括相关的显示、交互、时机和业务副作用。例如点收藏时，可以少绑几行，但仍要对同一条目执行原来的收藏操作，并按原约定处理成功、失败和重试。用已有需求、接口约定、测试或实际行为建立对照；缺少文档时，保留现有行为。若某个改法依赖对需求的猜测，跳过该改法，继续找能保持行为的方案。

**已确认的原有 bug 是例外。** 在优化请求中，可以顺手修复受影响路径上已有的缺陷。先指出预期行为的依据，再用改动前的复现、失败用例或清楚的代码路径证明实际偏差；修后用同一场景验证恢复预期。把这项修复与性能收益分别记录。审查请求只报告发现，范围外的问题单列。

## 从用户操作开始

用户说“**分析**”时，只读排查，到诊断结论和复测建议为止。用户说“**优化**”时，先确认要保留的行为，能复现就记录改前表现，再针对有证据的问题做最小改动，用同一动作复测。

- **用户指定整个页面时**，列出页面实际使用的所有 RecyclerView（含嵌套列表），以及会触发它们加载、滚动或更新的主要操作。可以从用户最困扰或证据最明确的一项开始，再逐项排查其余操作。执行优化任务时，对确认的问题逐项优化，对保留现状的项记下依据。
- **用户指定某个列表或操作时**，聚焦该范围，并核对共用同一处改动的其他入口。
- **只有源码**：从选定的动作追到实际执行的 Adapter、绑定、布局或数据更新代码，包括基类和委托。指出能确认的多余工作，并给出一个能验证或推翻卡顿猜测的动作。
- **已有 System Trace 或 Perfetto 记录**：先找该操作及后续界面更新对应的超时帧，再沿占时的绑定、布局、绘制等工作回查代码。若时间花在列表之外，报告实际耗时的位置。[Android 慢帧诊断](https://developer.android.com/topic/performance/issues/render)

用“慢帧上发生几次 × 每次能省多少”比较候选项，收益相近时优先改动和回归成本低的。P0 优先排查，P1 依场景处理，P2 需要对照试验。串图、错选等正确性缺陷可以单独报告。

### 会话进度

在支持中途发消息的会话里，开始工作和进入下一阶段时各发一行：`[当前步骤/总步骤] 阶段 · 正在做的具体事情`。同一阶段耗时较长时，有实质发现或遇到阻碍再更新。最后一阶段的结果可以直接写在最终答复里。

按本次请求确定总步数。常见的划分和消息示例如下：

- **只分析，通常 3 步**：定位列表 → 核对证据 → 给出结论。例：`[2/3] 核对证据 · 已找到收藏回调，正在检查它会通知哪些行刷新。`
- **完整优化，通常 5 步**：定位列表 → 核对原因和改前表现 → 修改代码 → 验证原有行为 → 对比性能。例：`[4/5] 验证原有行为 · 正在复查收藏保存失败后，星标能否恢复。`

步骤编号只表示当前阶段。完成约定范围的排查后，若没有适合的改动，按实际检查结果交付。

### 如何扫描

安装方式和提问示例见发布仓库首页的 README。

下列命令可在项目根目录运行。有 IDE 时也可用 Find Usages 追调用。排除构建产物，并补查项目实际使用的封装名。

```sh
rg -n -g '*.{kt,java,xml}' -g '!**/build/**' 'RecyclerView|ListAdapter|AsyncListDiffer|on(Create|Bind)ViewHolder|onViewRecycled'
rg -n -g '*.{kt,java}' -g '!**/build/**' 'notify(DataSet|Item)|submitList|setAdapter|swapAdapter|\.adapter\s*=|[pP]refetchItemCount|RecycledViewPool|setItemViewCacheSize|setIsRecyclable'
```

```text
对每个可到达的列表：
    找到用户动作会调用的更新、绑定和布局代码，记录 文件:行号
    用下表“命中条件”核对上下文；只有关键词 → 继续追调用
    若现状已偏离有依据的预期 → 按“已确认的原有 bug”处理
    对性能候选写出必须保留的行为；方案会改变其中一项 → 排除该方案
    若代码符合但尚无设备记录 → 列出复现动作与预期信号，具备条件就实测
    若慢帧与该调用吻合 → 比较最小改法和风险，选一项做对照
    若目标动作触发不到、契约不满足或测量无收益 → 记录原因，跳过
若没有有依据且能保留原有行为的优化项 → 报告检查结果，保留现有实现
```

## 四个完整条目

以下 Kotlin 均为局部示例。沿用目标项目的 Adapter、行模型和线程约定。

### P0 · 每绑一行都在查整张表

**判断与收益。** 向前滚动时查看 `RV OnBindView` 或对应的 bind 切片，并追进自定义 getter。例如每张卡片都在所有分类里找名字，绑定 K 行最多要查 K 遍分类表。把这项工作移到数据发生变化时，绑定只需读字段。

**改法。** 例中分类 ID 唯一，缺失分类继续显示空串。在生成展示快照处建一次索引；当条目或分类变化时重新生成。大批量转换沿用数据层现有的后台计算路径，结果按版本顺序交回 UI。

```kotlin
// 输入是同一版条目和分类快照
val labelById = categories.associate { it.id to it.label }
val rows = items.map { item ->
    Row(item.id, item.title, labelById[item.categoryId].orEmpty())
}

// Adapter 的完整 bind 中
holder.title.text = row.title
holder.category.text = row.categoryLabel
```

**反例与风险。** 把 `firstOrNull` 换成 bind 里的 `associate` 仍会逐行遍历，还会逐行分配 Map。若允许重复键，`associate` 保留最后一个，需按原有匹配规则处理。若整批结果仍在慢帧内生成，卡点只是换了位置。

**验证。** 用相同长列表快滑，对比慢帧内 bind 的总耗时和整段滚动的超时帧；再修改分类名，确认可见行与回滑行都更新。

### P0 · 点一个星标，只更新受影响的行和控件

**判断与收益。** 点星标时看通知的调用方。若出现整表通知、重设 adapter 或一屏都重绑，先缩到这一行。若这行完整绑定又会重启图片请求，再用 payload（本次哪些字段变了的提示）缩到星标。

**改法。** 保留原有点击、持久化和失败处理，只改 Adapter 收到状态后的刷新范围。例中普通 Adapter 持有展示用的行列表，行本身不可变。状态回调在主线程按行 ID 定位，因此插入或重排后仍更新正确的照片。若业务已有乐观更新和失败回滚，两次状态变化都走同一个刷新入口。

```kotlin
private object StarChanged

private fun onStarStateChanged(rowId: Long, starred: Boolean) {
    val pos = rows.indexOfFirst { it.rowId == rowId }
    if (pos < 0) return
    val old = rows[pos]
    rows[pos] = old.copy(starred = starred)
    notifyItemChanged(pos, StarChanged)
}

override fun onBindViewHolder(holder: CardHolder, position: Int) {
    val row = rows[position]
    holder.bindFull(row) // 写齐标题、图片、星标，以及星标的无障碍状态
}

override fun onBindViewHolder(holder: CardHolder, position: Int, payloads: MutableList<Any>) {
    if (payloads.isNotEmpty() && payloads.all { it === StarChanged }) {
        holder.bindStar(rows[position].starred) // 与完整绑定共用星标的呈现逻辑
        return
    }
    onBindViewHolder(holder, position)
}
```

**反例与风险。** 仅翻转屏幕上星标的颜色，回滑后会读到旧值。离屏时 payload 可能丢失，多次更新也可能合并。完整绑定必须从最新数据恢复画面。处理单选时要更新旧选中行和新选中行。[Adapter 的局部绑定契约](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter)

**验证。** 点 B 收藏，在保存结果返回前往 B 前面插入 A，再让保存失败。若原约定要求回滚，应只更新 B 当前行的星标，并保留失败提示。另测快速连点、滑出再滑回，确认显示正确，且星标更新不重载图片。

### P1 · 收到整份新列表，找出实际变动的行

**判断与收益。** 上游只给一份新的有序列表，变化位置未知，每次都全量通知。若只有少量行变化，差分可减少绑定与布局。已知精确的增删改事件可直接用对应的通知。

**改法。** 普通 Adapter 可用 `ListAdapter`，已有基类需要保留时用 `AsyncListDiffer` 并让条数和绑定统一读取其 `currentList`。两者会调度快照间的差分。需要自己控制时序时才直接用 `DiffUtil.calculateDiff`；大列表在后台计算，主线程确认结果仍对应当前版本，再替换数据并分发更新。

```kotlin
data class Card(val rowId: Long, val title: String, val starred: Boolean)

object CardDiff : DiffUtil.ItemCallback<Card>() {
    override fun areItemsTheSame(old: Card, new: Card) = old.rowId == new.rowId
    override fun areContentsTheSame(old: Card, new: Card) = old == new
}

// 卡片 Adapter 继承 ListAdapter<Card, CardHolder>(CardDiff)
// 在状态出口提交一份新快照，完整 bind 从 getItem(position) 取值
adapter.submitList(nextCards)
```

**反例与风险。** 改了旧行对象再复制外层 List，新旧快照仍可能同时看到新值，导致差分漏报。上例的三个字段均不可变，`rowId` 唯一标识列表中的一行。可变嵌套对象、外部显示状态或昂贵的 `equals` 需要单独核查。[DiffUtil 契约](https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil)

**验证。** 分别只改标题、移动一行、连续快速提交两版；最终顺序和文字应等于最后一版。对比一次小变更涉及的绑定数、主线程耗时和帧结果。

### P1 · 下一条横排滑入时才集中创建卡片

**判断与收益。** 外层纵向 RecyclerView 套内层横向 RecyclerView。每次新横排露头，慢帧里都挤着几张内层卡片的 create/bind。先确认内层 Adapter 和 LayoutManager 已经复用，再试把首批卡片的一部分准备工作提前。

**改法。** 在创建**内层** LayoutManager 的位置设置首批预取数。例如横排首次展示约四张，拿 4 与原配置做对照。数量按目标布局首批实际可见项估计。

```kotlin
val manager = LinearLayoutManager(inner.context, RecyclerView.HORIZONTAL, false)
manager.initialPrefetchItemCount = 4
inner.layoutManager = manager
```

**反例与风险。** 给只有一个普通网格的页面照填 4，并不会触发这里描述的嵌套首批预取。给每个横排填 50 会增加无用工作和驻留。GapWorker 会尝试在 UI 线程提前取 Holder；帧间余量有限，昂贵的 bind 仍要优化。[LinearLayoutManager 预取契约](https://developer.android.com/reference/androidx/recyclerview/widget/LinearLayoutManager#setInitialPrefetchItemCount(int))

**验证。** 反复把新横排滑入屏幕，看入屏帧内的 create/bind 是否减少，再看整段滚动的超时帧和内存峰值；只看到工作被提前不足以证明受益。

## 其余检查项

片段表示具体改动位置。诸如 `renderState` 的名字代表业务层已有或需要表达的操作，图片示例使用 Glide 的 API；实际修改采用项目现有图片库。

| 优先级与优化项 | 命中条件 | 改法与片段 | 收益 | 风险或反例 |
|---|---|---|---|---|
| P0 高频状态 | 同一行多次收到数据，但屏幕显示的进度与状态相同 | 在单条任务的展示流上用 `map { it.renderState() }.distinctUntilChanged()` | 少发无用刷新 | 展示状态应含百分比及运行、完成、失败等状态。多任务按行区分，业务事件仍逐个处理 |
| P0 缩略图尺寸 | 实际解码尺寸远超控件像素，慢帧伴随解码竞争、上传或 GC | 在请求处使用能推导大小的 ImageView target，必要时 `load(url).override(widthPx, heightPx).into(view)` | 减少像素处理及内存 | 用实测目标像素。已有正确采样时跳过；宽高为 0、用 dp 数值当 px 都会出错 |
| P0 有界视口 | 首屏只显示几行，首轮绑定的不同条目数却随总数增长，实测列表高度接近全部内容高度 | 给列表有界高度。滚动页头可用 `rv.adapter = ConcatAdapter(header, body)`；网格全宽页头用 `SpanSizeLookup` 返回总列数，正文沿用原跨列规则 | 恢复按屏幕所需创建 | 同几行反复 bind 应先查刷新来源。保留页头滚动、焦点和位置恢复 |
| P1 创建与完整绑定 | create 读取具体行；或 A→B 复用后残留图标 | 按 type 用 `inflate(layout, parent, false)`；Holder 保存控件引用。bind 同时写两种状态，如 `badge.isVisible = row.hasBadge` | 少查控件、消除复用错态和补救刷新 | 在创建时设置与数据无关的监听器合理。点击时取当前身份或位置，检查 NO_POSITION |
| P1 布局与过度绘制 | 慢帧花在测量或绘制，Layout Inspector 或 GPU 过度绘制视图指向该行 | 在 item XML 去掉重复容器或不透明层下的重复背景；罕见且重的区域可用 `ViewStub` | 减少重复测量或像素填充 | 回归点击范围、焦点和首次展开；只凭层级数删容器可能无收益 |
| P1 内层列表复用 | 外层每次 bind 都重新设置内层 Adapter/布局管理器 | 把 `inner.adapter = cards` 放在外层 Holder 初始化处，bind 只做 `cards.submitList(row.cards)` | 减少对象创建和整排失效 | 以横排身份重置或恢复滚动位置，验证外层复用时不闪现上一排的数据 |
| P1 资源清理 | 堆或请求记录显示旧大图、任务被回收 Holder 持有，或晚到回调串图 | 重绑时替换该目标的旧请求，包括新行无图时；在 `onViewRecycled` 用图片库清理，如 `Glide.with(image).clear(image)`。页面统一观察回收可用 `addRecyclerListener` | 减少驻留、错图及无效工作 | detach 后可能直接重新 attach；仅在可见时运行的任务在这对回调中暂停和恢复。避免同一资源重复清理 |
| P1 共享回收池 | 横排间卡片契约相同，前排已经回收，后排仍大量 create | 在页面创建一个池，交给各内层列表 `inner.setRecycledViewPool(pool)` | 跨排少 inflate | 相同 type 数字须兼容 Holder、布局、绑定及点击行为，监听器不能捕获旧 Adapter；池生命周期与页面对齐 |
| P1 恢复按类型复用 | 热身后同型卡片不断 create，同时 type 随 position 增长或长期禁止回收 | `getItemViewType(position) = rows[position].layoutType`；删除无依据的 `setIsRecyclable(false)`，必要的临时禁用成对恢复 | 让已有 Holder 再次可用 | 视觉相似但绑定契约不同的类型需保留区分 |
| P1 固定列表外框 | 父布局决定 RecyclerView 自身宽高，内容更新后仍触发可省的布局工作 | 初始化处 `rv.setHasFixedSize(true)` | 部分更新少做布局 | 行高可变。保守做法是对随内容撑开的外框保留原配置 |
| P2 变化动画 | 已定位到额外的 change 动画，且已确认移除后仍保留原有操作反馈 | 符合条件时才试 `(rv.itemAnimator as? SimpleItemAnimator)?.supportsChangeAnimations = false`；只有已确认所有条目动效均可省略时才试 `rv.itemAnimator = null` | 少做额外动画 | 同一 animator 影响整个列表。若会消除选中、移动、插删等既有反馈，改查多余通知或动画内的绘制开销 |
| P2 稳定行 ID | 行能提供唯一且移动后不变的 Long，且有保持视觉连续性的需求 | Adapter 挂载前 `setHasStableIds(true)`，实现 `getItemId(position) = rows[position].rowId` | 帮助框架跨更新识别同一行 | position、可能重复的实体 ID 和哈希有错配风险；开关本身不能消除整表通知引起的重绑 |
| P2 离屏缓存 | 短距离回滑到相同有效条目仍有昂贵重绑 | 相对当前配置小步试 `rv.setItemViewCacheSize(n)` | 命中时可省再次绑定 | 占用已绑定行及图片内存，延后入池。比较回滑 bind 数、超时帧和内存 |
| P2 分类型池容量 | 同一 type 成批回收超过容量，稍后同类又大量 create | 只试该类 `pool.setMaxRecycledViews(type, n)` | 少创建空 Holder | 空池可能只是尚无回收。扩大上限不会预创建；通常仍需 bind |
| P2 快滑图片策略 | 已确认现有交互允许快滑期间延迟出图，且正确采样后的图片仍拖慢帧 | 仅在既有时机要求内延后本列表的重请求；`if (newState == RecyclerView.SCROLL_STATE_IDLE) loadVisibleImages()`，按当前行身份补图 | 少解码很快就滑过的图 | 网络等待时有占位图，不能推出允许推迟已有缓存图的显示。要求边滑边看图时跳过本项；验证滑动中、停滑后以及程序滚动时的出图行为 |

## 如何判定改动有效

- 改动前按任务范围列出应测场景，包括受改动影响的操作和分支。对每个优化项写清三件事：要减少什么工作（如重复绑定）、用什么衡量用户体验（如首屏内容出现时间）、哪些行为必须保留（如保存失败时恢复星标）。若多个入口共用改动，补测位置、数据或行为有差异的代表场景。
- 做性能对照时，保持同一真机、同一构建配置、动作、数据和缓存状态，冷图与暖图分别比较。每个对照场景重复多轮，记录帧数和轮次间波动。若整段交互的帧数据波动较大，再单独测量列表更新这段时间（例如从数据返回到画面更新完成），分别说明两个时间段的结果。
- Android 12（API 31）起可用 Macrobenchmark 的 `FrameTimingMetric` 看 `frameOverrunMs` P95/P99；正值表示晚于该帧截止时间。需要超时帧占比时，用同一窗口逐帧统计“超时帧数 / 总帧数”。较低系统可比较可用的 `frameDurationCpuMs` 和系统跟踪，并注明 CPU 耗时指标的局限。一次录制中的单个极值不能代表稳定改善。[帧指标说明](https://developer.android.com/reference/androidx/benchmark/macro/FrameTimingMetric)
- 同时核对原因指标（如 create/bind 次数）和用户结果（如超时帧、首屏内容出现时间），检查回滑、快速点选、重排、空图回退。图片或缓存改动加看内存峰值和 GC。达到约定目标、改善超出轮次波动且相关行为通过，才报告验证通过。
- 用改动前记录的动作核对受影响的原有行为，包括有约定的中间状态和失败路径。发现回归就修正或撤回本项改动，即使帧指标改善也不能通过。原有 bug 按已确认的预期验收，注明这一次有意纠正的差异。
- 交付前逐项核对应测场景。具备条件的测试必须全部执行；遇到能排除的阻碍，处理后继续测。只有确实缺少必要条件的测试才可标为“受阻”，并完成其余可做的验证。逐项说明源码判断、自动化测试和真机对照各自证实了什么。实测后未复现或数据有升有降，如实记录结果。对照无收益时保留原配置。

**只读分析示例（仅有源码，位置虚构）。** `PhotoAdapter.kt:84` 的收藏成功回调只改一行的星标，却调用了 `notifyDataSetChanged()`。源码能确认整表通知，实际重绑了几行、是否拖慢帧仍待测。请在目标机上等缩略图加载完，录下从点击收藏到保存回调后的列表刷新。若重绑占用了超时帧，可在获准优化后试单行通知，复查保存成功与失败回滚，并在相同条件下多轮对比。若超时帧出现在别处，继续查那一帧的耗时；若未复现，记录本轮结果。

## 页面级优化报告

整页优化默认交付一份独立的 Markdown 报告。聊天里给出关键结论、数字和报告链接。

1. **先说用户能看到什么。** 用日常用语写清做了哪个操作、改后少做了什么、体验有没有改善。例如：“以前点一行收藏，旁边四行也会重新填一遍内容。改后三次都只更新了点中的那一行。卡顿数据有升有降，还看不出点收藏更顺滑。”
2. **逐项交代查了什么。** 对照页面的操作清单，写明每项发现、对应代码位置、修改或保留的依据，以及原有行为的测试结果。
3. **让读者能复查数据。** 写明设备、构建配置、操作、数据和缓存条件。用表格列出每轮改前、改后的实测值及测量时段；有排除的轮次就注明原因。附上对应日志、跟踪文件或复现命令。
4. **仅在测试确实受阻时说明限制。** 写明具体场景、缺少的条件、已完成的验证、仍不能下的结论，以及条件补齐后怎么测。全部应测项已执行时，直接报告结果。
