---
layout: post
title: Jetpack Compose 学习
date: 2026-05-29
categories: 技术
tags: JetPack-Compose Android
---

> 让 Minimax 整了个 codebase，结果发现发送消息后消息没有刷新出来。是时候真正的开始学习 JetPack Compose 然后手工改了。

## `@Composable` 编译器插件的类型修饰符

包名：@androidx.compose.runtime.Composable

作用：告诉 Jetpack Compose 编译器，这是一个基于数据驱动 UI 的函数。

特性：

- 被装饰的函数，底层函数签名被 Compose 编译器重写，增加一个 Composer 实例用于追踪和构建 UI 树
- Composable 函数只能在另一个 Composable 里调用
- 数据驱动：当依赖的数据变化时，UI 自动重绘，这个过程叫 Recomposition, 或者“重组“

和 Reactive Native / Flutter 里的概念都是一致的。 UI = F(state).

重组的动力，来自 2 个：函数接收的外部 parameters, 内部 state.

- 基本可以接受任意参数；参数如果都是不可变的，或者用 @Immutable/@Stable 修饰，那么表明组件不会受到外部重组的影响。
- 内部定义了 mutableStateOf / Flow.collectAsState / SnapshotStateList，就有状态

## Compose 推荐的架构设计

如果直接写一个 Screen，常常要把 ViewModel 作为参数传进来，而它一般依赖 hiltViewModel() 注入, 让 Preview 构造复杂。

最佳实践：状态提升（State Hoisting）与 屏幕组件拆分

为了获得最好的预览体验和代码可测试性，业界标准的做法是采用 “Container - Content” 拆分模式。

Compose 推荐的架构是将组件分为两层：

1. 顶层：Container / Smart Component（智能/有状态组件）
  通常以 Screen 或 Page 结尾。
  这一层专门用来接收 ViewModel，负责订阅数据源、处理生命周期、分发业务事件,处理副作用，。它不需要高频复用，整个页面只有一个。
  不包含任何 UI 逻辑

2. 底层：Stateless Content / Dumb Component（呆萌/无状态组件）
  比如 MessageBubble、AudioPlayerBubble、Avatar。这一层绝对不碰 ViewModel。
  它们只接受最基础的、Immutable 的数据类型（如 String、Boolean、MessageUiModel）以及点击事件的 Lambda 回调。
  完全可以预览！



```Kotlin
// 1. 顶层页面：负责提线
@Composable
fun MessageListScreen(viewModel: MessageViewModel) {
    // 将 Flow 转化为 Compose State
    val messageList by viewModel.messageListState.collectAsState()

    LazyColumn {
        items(messageList) { uiModel ->
            // 2. 底层组件：只接受最小化、干净的数据
            MessageBubble(
                content = uiModel.content,
                isStarred = uiModel.isStarred,
                onStarClick = { viewModel.toggleStar(uiModel.id) } // 把动作通过 Lambda 传上来
            )
        }
    }
}

// 3. 底层组件：纯工具人，完美闭环
@Composable
fun MessageBubble(
    content: String,
    isStarred: Boolean,
    onStarClick: () -> Unit
) {
    // 纯粹的渲染逻辑，性能极高，可完美跳过重组，支持任意页面复用，Preview 极其简单
}
```

PS：如果组件依赖的参数多，可以把组件依赖的不可变参数列表放到一个 immutable 的 dataclass 里，命名为 xxxUiModel. 区别与 ViewModel, 这个就是给组件渲染用的直接参数，不可变。这个 UiModel 可以放到和这个组件一个文件里。


## 异步任务

在 Compose 中处理异步任务有 2 种方式：

- LaunchedEffect（自动触发）：如果是页面一加载（或数据一改变）就需要自动执行的异步任务（例如：一进入 LogTimelineScreen 就从底层 SQLDelight 数据库加载消息记录），用 LaunchedEffect。

- rememberCoroutineScope（用户触发）：如果是用户做了一个操作（点击、滑动）后才需要执行的异步任务（例如：点击按钮打开抽屉、点击按钮滚动列表到最底部、点击按钮保存一条新 Log），必须用 scope.launch。

## Domain / Data 依赖倒置

在 Data 层依赖 Domain 去做 Impl. 在 Domain 层定义 Interface / Model.

通过 Hilt 来绑定 Impl.

Data 数据  -> Domain.Model 的转换，可以在 Data 层定义 mapper, 或者直接写到 Data 层的 Repository 里。
绝对不能写到 Domain 层！ Domain 层对 Impl 是无感的。

这个算是数据设计的通用规范/标准设计模式了，不算是 Compose 特有。

## 数据库字段删除: Hard or Soft

客户端本地数据库（SQLDelight）：强烈推荐 【Hard Delete（物理删除）】

- 手机存储空间极度宝贵：如果用户注销了账号，或者删除了某个用户，你必须把该用户相关的图片、缓存、历史消息全部清理干净。逻辑删除（只改个标志位）会导致垃圾数据永久占用用户的手机空间，时间久了 App 就会变成“存储空间杀手”。

- 极简的级联删除（Cascade）： 在 SQLite 中，你只需开启外键约束，设置 ON DELETE CASCADE。删除了 user 表中的行，该用户的所有消息、状态、群成员记录会被数据库底层自动一并抹去。

服务端数据库：通常推荐 【Soft Delete（逻辑删除）/ 匿名化】

逻辑删除的痛点：
- 查询污染：你几乎所有的查询都必须带上 WHERE is_deleted = 0。
- 联合查询变复杂：查消息时，还得额外 Join 检查发送者是否已被删除。
- 唯一索引冲突：如果 username 是唯一的。用户 A 删除了账号（逻辑删除，记录还在），新用户 B 想用同一个 username 注册，就会因为唯一索引冲突而失败。

服务端删除的最佳实践：【匿名化（Anonymization）】

为了遵守隐私法律（如 GDPR 要求“被遗忘权”），同时又不破坏数据库的关联完整性，服务器端目前最流行的是**“匿名化物理删除”**：
- 当用户选择“注销账号”时，服务器执行一个事务：
  - 将该用户的 username、avatar_uri、email 等所有能识别个人身份的信息（PII）抹去，替换为 Ghost、已注销用户 或随机无意义字符。
  - 将该用户的 is_active 状态设为 false。
  - 保留主键 id 以及他们发过的消息。

- 效果：数据库关联没有断（不需要级联删除海量消息），但用户的个人隐私数据已经被物理擦除了。

特定场景的处理：

1. 用户注销：这个时候直接往服务器发送阻塞请求，待服务器处理完后，本地直接删除数据（数据库+Preference)
2. 服务器通知 xxx 资源已被删除：本地硬删除
3. 本地删除了某个东西：先软删除，同步给服务器；服务器完成同步后，本地再硬删除

## Flow 与 StateFlow

1. 在 ViewModel 层，有必要将 Flow （冷流）转为 StateFlow （热流）
   1. 避免重复的磁盘 I/O 操作（共享数据源）；否则每次 collect 都会触发上游执行
   2. 应用配置变更（如屏幕旋转）：屏幕旋转时 UI 会重组，时用 StateFlow 配合 started = SharingStarted.WhileSubscribed(5000) 可以避免重新加载数据
   3. UI 层需要状态而非事件：StateFlow 保证任何时候下游能都拿到值
   4. 支持同步获取最新值：可以通过 StateFlow.value 来同步获取值，而不需通过 Flow.first/collect 去异步收集
2. 什么时候没必要？
   1. 此 Flow 会被进一步组合：如果这个 Flow 不是单独暴露给 UI，而只是作为一个大的 UiState 的一部分（通过 combine 合并多个 Flow），那么可以在整体的 UiState 层面做 stateIn
   2. 单次消费：只是读一次 .first, 不需要监听变化
3. Repository 应提供 Flow，ViewModel 负责转为 StateFlow
   1. StateFlow 表示 UI 状态管理，它依赖 AndroidX 的生命周期（scope 参数！一般是 viewModelScope），而 Repository 不应该和特定的 ViewModel 绑定
   2. StateFlow 需要提供初值，而初值和 UI/特定业务 相关联的，在 Repository 层不应该绑定


## Modifier 是上层传进来还是自己内部控制？

通常需要作为参数“传来传去”（传递），但需要结合“内部编写”一起使用。

在 Compose 的设计规范中，推荐的做法是：
- 让外部（调用者）决定组件的大小和位置，
- 让内部（组件自身）决定其具体的内容和业务样式。

## suspend, withContext(Dispatches.IO), viewModelScope.launch

suspend 是一个面向协程的承诺：
1. 这个函数只能在协程环境里跑
2. 内部有挂起的点（协程调度退出当前函数、去跑别的协程的点）

withContext 是说切换“线程“ — 这和协程是正交的。

viewModelScope.launch 是在 viewModelScope 启动一个协程—所谓的启动，就是立刻创建一个 job，
job 里包含了大括号里的代码，然后把这个 job 提交给协程调度器后立刻就返回了！它是异步、非阻塞的。

所以 viewModel 里才频繁用这个 launch：因为它只是提交了任务，任务执行在另外的地方，从而不会阻塞 UI.

## Clean Architecture

清洁架构，要求 UI (presentation) 依赖 domain 层；data 也依赖 domain 层；
然后 domain 层只依赖 JVM 系统的东西。

写起来要多一些转换，但又觉得有一点道理—强迫你去拆分、归类。

特别是开始入门写 UseCase 后，感觉有点茅塞顿开的感觉：业务逻辑写到 UseCase, 依赖的基础操作写到 Repository (domain 层), UI 优先使用 UseCase. 一切都顺畅起来，不用再纠结哪个放哪里了。

当然抽象都是有代价了，前面起到的“类型转换“就是最直接的问题，比如 Android 的 Uri 就需要转成 String.
有洁癖的人有点纠结，但还是架构优先，稍微费一丢丢 CPU，还行吧。

## 避坑：在 UI 的 LaunchedEffect 里去调用一些修改 db 的 side effects

实际遇到的 2 个场景：

1. 进入注册页，需要直接触发注册逻辑 （app 设计使然）
2. 进入 Welcome 页，基于传入的 needCreateTopic 去调用 createTopic 逻辑

之前都是放到 LaunchedEffect(Unit) 里直接调就是。但这在每次 UI 重组时，会导致重复调用！

解决方法：

最推荐的还是，把这些 `进入就 xxx`的逻辑直接放到 viewModel 的 init 里（如果页面刚好对应 1 个 ViewModel，且参数满足要求，写到 init 里最好）；

如果不行，可以在 ViewModel 的调用函数里，增加一个 flag 用于跳过重复创建。因为 UI 触发(LaunchedEffect) 和 viewModel 函数执行都是在主线程，所以只要不把判断+设置的逻辑写到协程里(viewModelScope.launch)，也不用加锁，简单高效。

当然还可以在 UI 层设置 flag, 但用 rememberSavable 来持久化状态，但更麻烦，心理上也觉得不够稳定。

## where to put: 现在要创建一个 topic, 需要往主表和关联的 2 个表各自插数据，这个逻辑应该放到 UseCase 还是 Repository?

**DeepSeek**:

无脑放到 UseCase, Repo 应该只管自己表的 CRUD 操作。

- 如果需要向上暴露事务，可以在 Domain 层定义接口：

  ```kotlin
  // domain/TransactionManager.kt
  interface TransactionManager {
    suspend fun <T> withTransaction(block: suspend () -> T): T
  }
  ```

  然后在 data 层实现这个接口即可。

  ```kotlin
  // data/TransactionManagerImpl.kt
    class TransactionManagerImpl(
        private val db: MyDatabase // SQLDelight 数据库实例
    ) : TransactionManager {
        override suspend fun <T> withTransaction(block: suspend () -> T): T {
            return withContext(Dispatchers.IO) {
                db.transactionWithResult { // 假设 SQLDelight 提供了类似 API
                    block()
                }
            }
        }
    }
  ```

- 还有一种是定义 UnitOfWork, domain 层接口如下

  ```kotlin
    // domain/UnitOfWork.kt
    interface UnitOfWork {
        suspend fun <T> execute(block: suspend (UnitOfWork) -> T): T // execute in transaction
        fun getTopicRepository(): TopicRepository
        fun getTagRepository(): TagRepository
        // ... 可以获取其他 Repository
    }
  ```

  看到有点惊艳，这个一弄，相当于所有的 repo 和操作都可以写了啊。


**Gemini 3.5 Flash**

- 主要取决于这些操作是否需要保证事务原子性（Transaction）以及数据源的复杂程度。

- 如果这三个表的写入操作都是在同一个本地数据库中进行，且必须作为一个完整的事务执行（即要么全部成功，要么全部失败），那么这个逻辑更适合放在 Repository（或直接在 DAO）中。
  - 事务控制（ACID）： 数据库事务属于数据访问层的技术实现细节。UseCase 属于领域层（Domain Layer），不应该感知具体数据库事务
  - 接口一致性： Repository 向外暴露一个干净的接口（如 createTopic(topic, tags, attachments)），内部封装具体的表操作，使上层无需关心底层是如何分表存储的。

- 如果这三个表的写入涉及不同的数据源（例如：先通过网络 API 创建 Topic 拿到 ID，再往本地数据库写入关联表），或者涉及多个不同的 Repository，那么这个逻辑应该放在 UseCase 中。

看了两个的回答，都是受益匪浅啊。架构设计真的挺有意思的。

## Q: Domain model 耦合 UI 需求？


{% capture body %}
<div markdown="1">
Topic 目前有主表 Topics+3 个副表 (topic_members, topic_personal_state, topic_last_message)，
然后我 IM 主页显示 Topic 列表， 这里 有 2 个逻辑其实：1. 筛选出自己加入的 topic 2. 展示 topic, 展示时需要 topics, topic_personal_state 和 topic_last_message， topic_members 的一些部分信息。
我在想 Model 层怎么定义这个对应的 model 和查询逻辑。

目前我准备一次性全部查出来满足条件的 topic，但是返回 model 上，是一股脑独自全部返回？（有点难，特别是 members 可能是多行），还是说筛选出首页需要的字段——也就是单独定义一个首页需要的 Model. 但是这是不是又耦合了 UI 的逻辑？

有点纠结，最佳实践是什么？我想成熟的 IM 应用肯定都有最佳实践吧？
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Question"
   open=false
   content=body
%}


{% capture body %}
<div markdown="1">


在成熟的 IM 应用或复杂的移动端架构中，针对你描述的这种“主页会话列表（Conversation List）”场景，业界普遍采用的方案是读写分离（CQRS 思想）以及定义专用的领域查询模型（Read Model / Projection）。

下面为你梳理具体的最佳实践、模型定义方式以及如何解决 1:N（如群成员）的查询痛点。

**最佳实践**：定义专用的“会话”领域模型（并非耦合 UI）

你担心的“单独定义一个首页需要的 Model 会耦合 UI 逻辑”，其实是一个常见的误区。

在领域驱动设计（DDD）中，这个 Model 不叫“UI Model”，而叫 领域查询模型（Domain Read Model / Projection），通常命名为 Conversation 或 TopicSummary。
- 写模型（Write Model）：对应你数据库里的物理表（Topics, topic_members 等），它们用于保证数据的完整性和一致性。
- 读模型（Read Model）：对应业务上的一个概念。在 IM 中，“会话（Conversation）”本身就是一个高阶的业务实体，它天然就包含：主题信息、最后一条消息、个人未读状态、以及部分成员信息。

因此，单独定义一个 Conversation 模型放入 Domain 层，不仅没有耦合 UI，反而是高内聚、低耦合的表现。

**SQLDelight 中的查询逻辑设计**

为了保证性能，不建议分别查询各个表然后在 Kotlin 内存中进行 zip 或 map 组装（尤其是列表数据量大、滑动频繁时）。建议利用 SQLDelight 的多表 JOIN 一次性查出所需字段。

核心挑战：如何处理 1:N 的 topic_members？

主页列表通常不需要完整的成员列表，只需要：

- 成员总数（用于显示群人数）。
- 前几个成员的头像（用于合成群头像，通常最多 4 个）。

如果直接 LEFT JOIN topic_members，会导致数据集膨胀（一个 Topic 因为有 N 个成员而返回 N 行数据），这在分页查询中是灾难性的。

解决方案：

- 方案 A：利用 SQLite 的聚合函数（推荐）
  使用 GROUP_CONCAT 或 JSON 组装（如果 SQLite 版本支持），将前几个成员的头像或 ID 合并成一个字段返回，然后在 Kotlin 中解析。
- 方案 B：冗余设计（工业界常用）
  在 Topics 表中冗余一个 member_count 字段和 group_avatar_urls（以逗号分隔的字符串或 JSON 格式）。在群成员发生变化时，异步更新这两个字段。这样主页查询就变成了纯粹的 1:1 关联，性能极高。

</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Answer from Gemini 3.5 Flash"
   open=false
   content=body
%}

{% capture body %}
<div markdown="1">

DeepSeek 实在是讨好型人格，另外也有点说不清楚。

```
“是不是需要为 UI 单独设计 domain model？”

答案：不需要。 除非有明确的复用或性能需求，否则让 Domain/Data 层返回“扁平的全部数据”，让 UI 层（ViewModel）按需裁剪和转换，是最佳且最常用的实践。
```

```
你抓到了我表述中一个非常关键且容易误导人的点。非常抱歉，“原样”这个词我用得极不准确，它绝不意味着“不裁剪字段”或“SELECT *”。
```

一点点追问，总算是理解了它的观点吧（或者我期望的观点？）：

- 在 data 层，查询的时候就要基于 UI 需求，写好 SQL，取好需要的字段
- 在 domain 层，对 data 层的数据库字段做转换：最可能的就是类型转换，比如反序列化 avatar 路径，int -> bool 等
- 在 UI 层，针对 UI 逻辑做渲染需求的字段准备：最直观的例子就是时间，要从原始时间戳转为 “xx 分钟前“ 这种用户友好的样式

</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="DeepSeek 深度思考"
   open=false
   content=body
%}

所以结论就是，还是要针对 UI 需求去设计查询、domain model 等。而且这是必要的。

感觉自己对架构分层有点着魔了，而且容易走火入魔入了邪道啊。学习得太少，想得太多。

## Q: Domain 层的 UseCase 如何启动 WorkerManager 以及 chain

{% capture body %}
<div markdown="1">
Android jetpack Compose, Kotlin，我在开发一个类似 IM 的应用

在 domain 层的 UseCase 里，我想定义一个 save message media file 的 usecase, 大概步骤是
- insert basic message info to db, with raw file uri (from SAF)
- copy raw file to internal, and then update db with the copied file path
- generate thumbnail, and then update db with the thumbnail path
- update db to remove the raw file uri

这 4 步，我想在 Androird 层面用 WorkerManager 来依次运行，方便重试+保证稳定性。
我想知道，domain 层怎么写呢？主要是要调用 worker manager 来创建 task
目前想到的方式是定义一个 WorkerManager interface ，同时定义 worker manager 的 task definition，domain 层就是传这些 definition，在 data 层（Worker 层）实际执行，但是还需要支持这种 chain 的模式
另外，这种设计思路整体是对的吗？最佳实践是什么？
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Question"
   open=false
   content=body
%}

**Gemini 3.5 Flash**:

{% capture body %}
<div markdown="1">

```Kotlin
// domain/model/MediaProcessingTask.kt
// 定义一些与具体实现无关的任务定义
data class MediaTaskConfig(
    val messageId: String,
    val rawFileUri: String
)

// domain/repository/MediaProcessingScheduler.kt
interface MediaProcessingScheduler {
    /**
     * 调度媒体文件处理任务
     */
    fun scheduleMediaProcessing(config: MediaTaskConfig)
}

// domain/usecase/SaveMessageMediaUseCase.kt
class SaveMessageMediaUseCase(
    private val messageRepository: MessageRepository,
    private val mediaScheduler: MediaProcessingScheduler
) {
    suspend operator fun invoke(rawFileUri: String, chatSid: String): Result<Unit> {
        return try {
            // 1. 立即插入基本消息到 DB (状态为 Sending)，获取 Message ID
            val pendingMessage = createPendingMessage(rawFileUri, chatSid)
            val messageId = messageRepository.insertMessage(pendingMessage)
            
            // 2. 调用调度器去后台执行后续的拷贝、缩略图生成和更新操作
            mediaScheduler.scheduleMediaProcessing(
                MediaTaskConfig(
                    messageId = messageId,
                    rawFileUri = rawFileUri
                )
            )
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    private fun createPendingMessage(rawFileUri: String, chatSid: String): Message {
        // 构建一个临时的消息对象，包含原始的临时 URI 
        ...
    }
}
```

-> 也就是在 Domain 层面只需要发 1 个 task，然后在 worker 层面内部再去做：可以多个任务串联，也可以直接 1 个 worker 写完。

</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="如果要实现 WorkerManager "
   open=false
   content=body
%}

但是，创建 workmanager 可能并不是最佳的方式：

1. worker manager 调度是有延迟的，有可能调度到的时候，src uri 权限已经没了
   权限丢失的 workaround: 可以直接申请 persistable 权限，但是一个应用可申请 persistable 的权限数量是受限的—所以在完成任务或者彻底失败后，需要 release 掉这个权限！
2. worker manager 同样不能 100% 保证不被杀，都要考虑任务失败的情况

## Q: IM 应用里保持消息文件的最佳实践

{% capture body %}
<div markdown="1">
IM 应用的最佳实践：“即用即弃，即时拷贝”

1. 在 IM 应用中，通用的做法是将 SAF 返回的 URI 视为临时的一次性通道，遵循**“立即读取、立即拷贝、尽早释放”**的原则。
推荐的优化流程：
  - 不需要申请永久权限，而是微调你的架构流程，将“拷贝”这一步的优先级提前或优化：
  - 临时权限的有效期：通过 ActivityResultContracts.GetContent 或 StartActivityForResult 获取的 URI 临时权限，在应用进程存活期间通常都是有效的。

2. 最佳方案：在入队 WorkManager 前（或在 Repository 中）同步完成“拷贝到临时缓存”：
   
  - 当用户在 UI 界面选好文件后，立刻在主进程的协程（Repository 级别）中，将该 URI 的文件流复制到应用的内部缓存目录（例如 context.cacheDir）下一个临时的文件中。
  - 这个拷贝操作是在当前进程生命周期内立即执行的，因此绝对不会遇到权限失效的问题。
  - 拷贝完成后，你得到了一个完全属于你应用私有的临时文件路径（例如 app_cache/temp_12345.jpg）。

3. 将临时文件路径传递给 WorkManager：
  - 此时，你启动 WorkManager，传递的是这个私有临时文件路径，而不是原始的 SAF URI。
  - WorkManager 即使延迟了几分钟甚至几小时执行，它读取自己沙盒内的临时文件也不需要任何系统权限。
  - 后续的 Worker 步骤变为：
  - 从临时目录移动到正式的内部存储目录。
    - 生成缩略图。
    - 数据库更新，并删除临时文件。

因为应用后台、被杀导致流程失败的解决方案

在移动端开发中，“用户强杀 App”通常被视为一种显式的、用户主动中止行为。大多数 IM 应用（包括微信、Telegram 等）在这种极端情况下，会允许本次发送任务失败。

核心流程：

- 状态标记：
  - 在数据库中插入消息时，初始状态设为 Draft（草稿）或 Sending（发送中），并记录临时拷贝的目标路径。

- 异常清理：
  - 每次 App 启动时，或者 WorkManager 发现任务因权限丢失而失败时：
    - 将该消息状态置为 SendFailed（发送失败）。
    - 并在 UI 上给这条消息显示一个**“红色的感叹号”**。
    - 清理掉之前可能拷贝了一半的半截文件。

- 用户行为：
  - 用户在聊天界面看到“发送失败”后，点击“重试”按钮。此时因为之前的临时 URI 已经失效，App 会提示用户“文件已失效，请重新选择并发送”。

总结：IM 开发的黄金法则

| 阶段                                  | 推荐技术                          | 为什么？                                         | 如果被杀怎么办？                                                                                          |
| :------------------------------------ | :-------------------------------- | :----------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **1. 插入数据库 + 拷贝 + 生成缩略图** | **主进程协程 (`Dispatchers.IO`)** | 保证 UI 零延迟响应，立刻显示缩略图，顺滑度最高。 | 冷启动对账机制：检测 `Sending` 状态，无本地文件则标记为 `FAILED`。                                        |
| **2. 小文件上传 (< 20MB)**            | **应用级别的协程 / 任务队列**     | 快速发送，逻辑简单。                             | 冷启动对账机制：检测到有本地文件，自动重新触发上传或标记为 `FAILED`。                                     |
| **3. 大文件发送 / 后台静默发送**      | **WorkManager**                   | 保证应用退到后台、锁屏后，大文件依然能慢慢传完。 | 结合“方案一”的 `releasePersistableUriPermission` 机制，或者确保 Worker 启动前文件已经安全存在于缓存目录。 |

</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="最佳实践推荐"
   open=false
   content=body
%}

最后，缩略图推荐放到永久目录，自定义删除逻辑，或者给用户清理的选项。放到系统的 cache 目录，其并不可控，而 thumbnail 对 IM 是至关重要的！

## Q: 怎么把路由里的参数，传给 ViewModel?

当前的做法

```kotlin
// navigation
composable<MainScreen.TopicTimeline> { backStackEntry ->
    val route: MainScreen.TopicTimeline = backStackEntry.toRoute()
    TimelineScreen(
        topicId = route.topicId,
        onBack = { navController.popBackStack() },
        onSettingsClick = { topicId ->
            navController.navigate(MainScreen.TopicSettings(topicId))
        })

}

// TimelineScreen
@Composable
fun TimelineScreen(
    topicId: TopicId,
    onBack: () -> Unit,
    onSettingsClick: (TopicId) -> Unit,
    viewModel: TimelineViewModel = hiltViewModel(),
) {
    val uiState by viewModel.contentUiState.collectAsState()

    LaunchedEffect(topicId) {
        viewModel.loadTopic(topicId)
}

// viewModel
@HiltViewModel
class TimelineViewModel @Inject constructor(
    userRepository: UserRepository,
    private val topicRepository: TopicRepository,
    private val messageRepository: MessageRepository,
    private val storagePathUseCase: StoragePathUseCase,
    private val sendFileMessageUseCase: SendFileMessageUseCases,
    @param:ApplicationContext private val context: Context,
) : ViewModel() {
  fun loadTopic(topicId: TopicId) {
  _topicId.value = topicId
  }
}

```

是通过 UI LaunchedEffect 传递的，是最佳实践吗？

{% capture body %}
<div markdown="1">
通过 LaunchedEffect 在 UI 层接收参数再传给 ViewModel，确实不是最佳实践。
这样做有几个缺点：
- UI 与业务逻辑耦合：UI 层变成了“中转站”，不仅要负责渲染，还要负责把路由参数“搬运”给 ViewModel。
- 生命周期/重绘隐患：LaunchedEffect 会在 Composable 首次进入树时执行，虽然能用，但容易因为重绘（Recomposition）或参数变化引发不必要的二次加载。
- 代码冗余：NavHost、Screen、ViewModel 三者都在传递同一个 topicId。

🏆 最佳实践：使用 SavedStateHandle
Android 官方（特别是在使用 Navigation Compose 2.8.0+ 的类型安全路由时）推荐的实践是：让 ViewModel 直接从 SavedStateHandle 中读取路由参数。
Hilt 会自动将包含路由参数的 SavedStateHandle 注入到 ViewModel 中，你完全不需要在 Composable 里手动传递参数。

1. 修改 ViewModel（核心变化）
   在 ViewModel 中注入 SavedStateHandle，并使用 savedStateHandle.toRoute<T>() 直接解析出路由对象：

   ```kotlin
    import androidx.lifecycle.SavedStateHandle
    import androidx.navigation.toRoute

    @HiltViewModel
    class TimelineViewModel @Inject constructor(
        savedStateHandle: SavedStateHandle, // 1. 注入 SavedStateHandle
        userRepository: UserRepository,
        private val topicRepository: TopicRepository,
        private val messageRepository: MessageRepository,
        private val storagePathUseCase: StoragePathUseCase,
        private val sendFileMessageUseCase: SendFileMessageUseCases,
        @param:ApplicationContext private val context: Context,
    ) : ViewModel() {

        // 2. 直接从 SavedStateHandle 提取类型安全的 Route 对象！
        private val route: MainScreen.TopicTimeline = savedStateHandle.toRoute()
        val topicId: TopicId = route.topicId

        init {
            // 3. 在 init 块中直接加载数据，无需等待 UI 的 LaunchedEffect
            loadTopic(topicId)
        }
   ```

2. 精简 Composable (TimelineScreen)
   UI 层现在变得非常干净，完全不需要关心 topicId 是什么，也不需要 LaunchedEffect：

3. 精简 NavHost 路由配置
   在 NavHost 中，你甚至不需要手动 backStackEntry.toRoute() 并传给 Screen 了：

🌟 为什么这是最佳实践？（优势总结）

- 绝对解耦：
  NavHost 不需要拆解参数。
  Screen（UI）不需要知道路由参数的存在。
  ViewModel 依靠 Hilt 自动获取它所需要的数据。

- 抗系统杀进程（Process Death）：
  SavedStateHandle 中的数据是由系统保存的。如果应用在后台因为内存不足被系统杀掉，用户重新打开时，SavedStateHandle 依然能自动恢复这个 topicId，而不需要重新通过 UI 传递。

- 性能更好，无副作用：
  移除了 LaunchedEffect，避免了 Compose 首次绘制时的异步“闪烁”或不必要的协程调度，数据在 ViewModel 初始化（init）时就已经开始加载了。

- 单向数据流更纯粹：
  路由参数作为 ViewModel 的初始输入，ViewModel 产出 UI State，UI 只做纯粹的展示。


</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Gemini 3.6 flash"
   open=false
   content=body
%}

## Q: ViewModel 生命周期是什么？是导航到页面的那一刻开始，页面完全弹栈时结束吗？是怎么确定的？

{% capture body %}
<div markdown="1">
你的理解完全正确！
它的生命周期确实是：从导航到这个界面的那一刻（入栈）开始，到这个界面完全弹栈（Pop）时结束。

我们可以把 `TimelineViewModel` 的生命周期分为以下几个阶段：

1. 创建（Birth）
* **触发时机**：当你调用 `navController.navigate(MainScreen.TopicTimeline(...))`。
* **发生什么**：
  1. Navigation 在返回栈中压入一个新的 `NavBackStackEntry`。
  2. Compose 开始渲染 `TimelineScreen`。
  3. 执行到 `hiltViewModel()`，发现这个 `NavBackStackEntry` 里还没有 `TimelineViewModel`。
  4. Hilt 实例化 `TimelineViewModel`（执行 `init` 代码块，从 `SavedStateHandle` 读取参数）。

2. 存活与暂停（Life & Pause）
* **场景 A：屏幕旋转 / 配置变更**
  * `NavBackStackEntry` 会被系统保留，因此 `TimelineViewModel` **不会**被销毁，数据依然保留。
* **场景 B：跳转到下一个界面（例如点击进入 `TopicSettings`）**
  * 此时 `TopicTimeline` 处于**栈顶下方**（被覆盖了）。
  * **注意**：此时 `TimelineViewModel` **依然存活**，并没有被销毁！因为它的 `NavBackStackEntry` 还在返回栈里。当你从设置页返回时，TimelineViewModel 不需要重新创建，数据依然在。

3. 销毁（Death）
* **触发时机**：
  1. 用户点击返回键，或者代码执行了 `navController.popBackStack()`。
  2. 使用 `popUpTo` 导航，导致 `TopicTimeline` 被清理出了返回栈。
* **发生什么**：
  1. 这个 `NavBackStackEntry` 从返回栈中被永久移除并销毁。
  2. `NavBackStackEntry` 会通知它持有的 `ViewModelStore` 进行清理。
  3. `TimelineViewModel.onCleared()` 被调用，ViewModel 彻底释放内存。

</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Gemini 3.6 flash response"
   open=false
   content=body
%}


## Q: currentUserId 是应该通过导航传递，还是通过在 viewModel 内 observe flow?

{% capture body %}
<div markdown="1">
**对于“当前登录用户的 `userId`”，强烈建议在 ViewModel 中通过 `UserRepository` / `SessionManager` 监听流（如你的第二种方案），而不是作为导航参数传递。**

只有当 `userId` 代表**“目标用户/其他人”**（例如查看“张三的个人主页”）时，才应该作为导航参数传递。

下面是详细的原因分析和最佳实践说明：

---

一、为什么不建议将“当前用户 ID”放在导航参数中？

1. **违背单一真实数据源 (Single Source of Truth - SSOT)**
   用户登录状态、Session 信息的控制权应该属于 `UserRepository` 或 `AuthManager`。如果把 `userId` 传进 Route，导航栈（BackStack）就会持有这个状态。
2. **状态过期/不一致问题 (Stale Data)**
   如果在深层页面中，用户在后台退出了登录、Token 过期，或者切换了账号：
   * **导航参数方案**：导航栈里的旧页面依然保存着旧的 `userId`，可能会导致用旧 ID 发起请求或展示脏数据。
   * **流监听方案**：`UserRepository` 中的 Flow 一旦发出 `null` 或新 `userId`，所有 ViewModel 会自动响应（例如清空数据或触发重定向）。
3. **路由污染 (Route Pollution)**
   如果几乎每个页面（Home、Timeline、Settings 等）都需要 `userId`，你就必须在每个 Route 里都加上 `userId` 参数。这会让 Route 定义变得非常冗余且难以维护。


二、最佳实践方案

1. 分工明确
* **导航参数 (Route)**：只传递**页面独有**的、**定位资源**所需的参数（如 `topicId`, `articleId`, `targetUserId`）。
* **ViewModel / Repository**：负责获取全局的**上下文/状态**（如 `currentUserId`, `networkStatus`, `themeMode`）。


</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Gemini 3.6 flash"
   open=false
   content=body
%}

## Q: 如果一个 Screen 下面，两个 viewModel 需要互操作，或者 Screen 层面要调用子组件 ViewModel 的操作，该咋做？

最简单的方法，还是把 **Screen 当做多个 ViewModel 的协调器**。

如果需要在 ViewModel 之间做一些互操作，那么可以这么做：
1. 在 ScreenRoute (smart 组件) 里直接注入 2 个 viewModel: Screen(viewModelA, viewModelB)
2. 利用已有的两个 viewModel，写好交互操作的 action, 传入到需要的地方
3. 关键点来了：将 2 个 viewModel 对应的 ScreenRoute, 通过 Lambda 函数传给 ScreenContent (dumb 组件)，这种方式，也就保证了 ScreenContent 还是可以方便 preview 的！

```kotlin
@Composable
fun TopicLogScreen(
    ...
    timelineViewModel: TimelineViewModel = hiltViewModel(),
    composerViewModel: MessageComposerViewModel = hiltViewModel(),
) {

    val focusManager = LocalFocusManager.current

    val handleComposerDismiss = { // 互操作
        focusManager.clearFocus()
        composerViewModel.clearInputMode()
    }

    TopicLogContent(
        ...
        // ViewModel 对应的组件，这里通过 lambda 传递
        timelineSection = {
            TimelineScreen(
                // 传递互操作
                onTapOutside = handleComposerDismiss,
                onDragList = handleComposerDismiss,
                timelineViewModel = timelineViewModel,
            )
        },
        composerSection = {
            MessageComposer(
                onNavigateBack = onNavigateBack,
                viewModel = composerViewModel,
            )
        },
        handleComposerDismiss = handleComposerDismiss
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
private fun TopicLogContent(
    ...
    // 这个 lambda 同样可以接受参数, 所以也可以接受来自 Content 部分的内容
    timelineSection: @Composable () -> Unit,
    composerSection: @Composable () -> Unit,
    // 传递互操作
    handleComposerDismiss: () -> Unit,
) {

  Column() {
    Box(
      modifier = modifier
          .weight(1f)
          .pointerInput(Unit) {
              detectTapGestures {
                  handleComposerDismiss()
              }
          }) {
      timelineSection()
    }
    composerSection()
  }
}
```

## Q: 事件回调的命名方式

{% capture body %}
<div markdown="1">
```kotlin
@Composable
fun HomeScreen(
onClickTopic: (TopicId) -> Unit,
onClickAppSettings: () -> Unit,
onClickTopicSettings: (TopicId) -> Unit,
onCreateTopic: () -> Unit,
modifier: Modifier = Modifier,
viewModel: HomeViewModel = hiltViewModel(),
)
```

我这个 action 的命名该怎么优化，我都有点迷糊了
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Question"
   open=true
   content=body
%}

{% capture body %}
<div markdown="1">
这里的混淆主要源于两个原因：

1. **命名风格不统一**：有的用了 `onClick` + 名词（如 `onClickTopic`），有的又用了 `onCreate` + 名词（如 `onCreateTopic`）。
2. **`onCreateTopic` 语义模糊**：它读起来太像 Android 的生命周期方法（比如 `Activity.onCreate`），而不是一个用户触发的回调。

在 Jetpack Compose 和 Google 官方代码库（如 *Now in Android*）中，针对事件/回调（Actions）的命名主要有两种非常规范的优化思路：

---

方案一：`on` + [实体/名词] + [动作/词性] （⭐️ 最推荐，IDE 最友好）

这种模式将**实体名称**前置，最大的好处是：**IDE 的自动补全极其方便**。当你输入 `onTopic` 时，所有和 Topic 相关的回调都会聚在一起。

| 原命名 | 优化后 | 说明 |
| :--- | :--- | :--- |
| `onClickTopic` | **`onTopicClick`** | 实体 `Topic` + 动作 `Click` |
| `onClickTopicSettings` | **`onTopicSettingsClick`** | 实体 `TopicSettings` + 动作 `Click` |
| `onCreateTopic` | **`onTopicCreate`** 或 **`onTopicCreateClick`** | 避免了像生命周期 `onCreate` |
| `onClickAppSettings` | **`onAppSettingsClick`** | 实体 `AppSettings` + 动作 `Click` |

**优化后的代码：**
```kotlin
@Composable
fun HomeScreen(
    onTopicClick: (TopicId) -> Unit,
    onTopicSettingsClick: (TopicId) -> Unit,
    onTopicCreate: () -> Unit,
    onAppSettingsClick: () -> Unit,
    modifier: Modifier = Modifier,
)
```

---

方案二：`on` + [业务意图/动词] + [名词]（表达意图更明确）

如果这些回调大多数是用于**页面跳转**或**触发具体业务**的，可以用更具**业务语义**的动词（如 `Select`, `Open`, `NavigateTo`）替换掉偏低层级的 `Click`。

| 原命名 | 优化后 | 说明 |
| :--- | :--- | :--- |
| `onClickTopic` | **`onSelectTopic`** | 表达“选择/点击了某个 Topic” |
| `onClickTopicSettings` | **`onOpenTopicSettings`** | 表达“打开 Topic 设置” |
| `onCreateTopic` | **`onAddTopic`** 或 **`onCreateTopic`** | 表达“新增/创建 Topic” |
| `onClickAppSettings` | **`onOpenAppSettings`** | 表达“打开应用设置” |

**优化后的代码：**
```kotlin
@Composable
fun HomeScreen(
    onSelectTopic: (TopicId) -> Unit,
    onOpenTopicSettings: (TopicId) -> Unit,
    onAddTopic: () -> Unit,
    onOpenAppSettings: () -> Unit,
    modifier: Modifier = Modifier,
)
```

另外，如果区分 Route (stateful) 层和 Content (stateless) 层，还可以

* 在 UI 组件层：推荐写 **`onTopicClick`** 或 **`onSelectTopic`**。
* 在导航路由层：可以使用 **`onNavigateToTopic`**。

在 Google 官方的 *Now in Android* 等优秀架构项目中，这两种命名其实是**上下级配合使用**的：

```kotlin
// 1. 在 NavHost (导航配置层) 声明具体的跳转动作
NavHost(...) {
    composable("home") {
        HomeRoute(
            // 这一层明确知道是要执行 Navigation
            onNavigateToTopic = { topicId -> 
                navController.navigate("topic/$topicId") 
            }
        )
    }
}

// 2. 在 HomeRoute (中转层/容器层)
@Composable
fun HomeRoute(
    onNavigateToTopic: (TopicId) -> Unit, // 上层传进来的是“跳转”
    viewModel: HomeViewModel = hiltViewModel()
) {
    HomeScreen(
        // 传递给 UI 层时，转译为 UI 事件“选择 Topic”
        onSelectTopic = onNavigateToTopic 
    )
}

// 3. 在 HomeScreen (纯 UI 组件层)
@Composable
fun HomeScreen(
    onSelectTopic: (TopicId) -> Unit, // 纯 UI 层只关心“选择了哪个 Topic”
    modifier: Modifier = Modifier
) {
    TopicItem(
        onClick = { onSelectTopic(topic.id) }
    )
}
```


</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Gemini 3.6 Flash"
   open=false
   content=body
%}

## Q: ViewModel 里事件回调，要写鲁棒感觉好难啊？


{% capture body %}
<div markdown="1">
难的不是回调，是每次都在现场重新推导

你连续问了七八轮，其实每轮都在重新推导同一套东西。把推导过程压缩成**几条固定规则**，下次套用就行，不用再想。

### 规则 1：先问“状态迁移的值，能不能同步算出来”

这是决定用不用 CAS 的唯一分水岭。

| 情况 | 例子 | 做法 |
|---|---|---|
| **能同步算**（值只依赖当前状态 + 参数） | `Appending(current.detail, path)` | **同步迁移，不要 CAS**。放在 `launch` 之前，一行 `_state.value = ...` |
| **不能同步算**（值依赖 suspend / IO 结果） | `Active(newDraft)`，`newDraft` 要 IO | **必须 CAS 占位**，先写 `Creating`，成功再迁移 |

你前面 `onResumeRecording` 和 `onNewVoiceNote` 看起来一个简单一个复杂，本质区别就这一条。记住这个，80% 的纠结消失。

### 规则 2：状态机要“自包含”，别用两个布尔拼

`_isCreating: Boolean` + `_draftState: VoiceDraft?` 是两个状态要手动同步 → 一定会出现“一个复位了另一个没复位”的 bug。

**一个 sealed interface 表达完整状态**：

```kotlin
sealed interface VoiceDraftState {
    data object Idle
    data object Creating
    data class Active(val draft: VoiceDraft)
}
```

一个 `StateFlow` 装它，UI 绑它，门控也看它。**一个状态源，没有同步问题。**

### 规则 3：异步里每个“退出路径”都要复位

协程体里的状态迁移只有三种结局，**每种都要写**：

```kotlin
try {
    // 成功路径：CAS/赋值迁移到目标态
} catch (e: CancellationException) {
    // 取消路径：复位，rethrow
    throw e
} catch (e: Exception) {
    // 异常路径：复位 + 提示
} finally {
    // 如果用了占位标记，这里复位
}
```

你之前的 bug 全是漏了“异常路径”。**写完 try 块，先问：这里抛异常，状态停在哪？** 答不上来就是漏了。

### 规则 4：迁移用 `compareAndSet(自己claim的状态, 新状态)`，别裸赋值

```kotlin
// ❌ 会覆盖别人的写入
_draftState.value = VoiceDraftState.Idle

// ✅ 只从自己 claim 的状态迁出
_draftState.compareAndSet(VoiceDraftState.Creating, VoiceDraftState.Idle)
```

好处不是并发（你场景并发很低），是**状态机不变量**：任何时刻状态只能沿合法边迁移，非法写入静默失败。这是防御性编程，成本一行。

### 规则 5：线程只在一个地方纠结——状态写入的 `equals` 贵不贵

- `data object` / `data class` 只有廉价字段（Int、String、引用） → **随便哪个线程写，CAS 都便宜**。
- 状态里塞了 `Waveform` 这种重写 `equals` 的大对象 → **尽量让写入走 CAS 且 `expect` 是轻量态**（比如 `Creating` 这种 `data object`），避免每次写都 O(n) 比较。

你的 `VoiceDraftState` 方案已经天然满足——`Idle`/`Creating` 是 `data object`，CAS 极廉价。**这也是为什么它比之前的方案都好。**

### 规则 6：`launchWithAuth` 这种“同步返回 null”的封装，宁可拆开

```kotlin
val userId = (authState.value as? Authenticated)?.userId ?: return
viewModelScope.launch(Dispatchers.IO) { ... }
```

比 `launchWithAuth { }` + `if (job == null)` 少一个分支、少一个“必须手动复位”的坑。**封装如果带来“额外的失败出口”，就是负资产。**

### 把六条套到你现在的代码

```kotlin
fun onNewVoiceNote() {
    // 规则1：值依赖IO → CAS占位；规则4：CAS迁移
    if (!_draftState.compareAndSet(Idle, Creating)) return
    // 规则6：提前解包
    val userId = (authState.value as? Authenticated)?.userId
        ?: return _draftState.compareAndSet(Creating, Idle)

    viewModelScope.launch(Dispatchers.IO) {
        try {                                          // 规则3：三种结局
            val draft = draftUseCase.newVoiceDraft(userId)
            coordinator.onDirectLock(...).fold(
                onSuccess = { _draftState.compareAndSet(Creating, Active(draft)) },
                onFailure = { e ->                         // 规则3
                    onShowSnackbar(...)
                    storageRepository.deleteFile(draft.path)
                    _draftState.compareAndSet(Creating, Idle)
                },
            )
        } catch (e: CancellationException) {
            _draftState.compareAndSet(Creating, Idle); throw e
        } catch (e: Exception) {
            Timber.e(e); onShowSnackbar(...)
            _draftState.compareAndSet(Creating, Idle)
        }
    }
}
```

写的时候**按规则检查，而不是按直觉推演**。

### 最后一句实话

你觉得难，是因为你一直在**从零设计**。真实工程里绝大多数回调就是：

> **同步能做就同步做；要异步就先占位；占位后每个出口都复位；迁移用 CAS。**

四句话。剩下的是业务细节，不是并发难题。你现在的方案已经是这四句话的正确实现，把上面那版补完，这个 ViewModel 就收工了——别再加 `Mutex`、`isLoading`、`withContext(Main)`，那些都是在你已经解决了问题之后**重新引入复杂度**。
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Notes"
   open=true
   content=body
%}