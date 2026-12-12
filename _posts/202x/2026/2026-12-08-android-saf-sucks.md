---
layout: post
title: Android SAF 设计为何这么垃圾？
date: 2026-12-08
categories: 杂谈
tags: Android-SAF
---

> 想要把数据存到用户的共享目录，不想/不能申请文件管理权限的情况下，只能用 SAF. 但这个东西实在太坑了。本文记录一下和 Gemini 4 Hydrogen 的对话，以及当前的封装。

## 真的很差吗？为啥这么差？

{% capture body %}
<div markdown="1">
**不是你没看懂，它是真的写得不好，而且底层模型本身就很别扭。**

在 Android 社区里，稍微对性能和稳定性有点追求的开发者，几乎都会把 `DocumentFile` 绕过去（就像你现在自己写 `UriPathUtil` 一样）。这不是你的错觉，而是**历史包袱 + 错误抽象**叠加的结果。

---

### 一、`DocumentFile` 到底烂在哪里？

`androidx.documentfile.provider.DocumentFile` 是当年 Android 5.0 时代 Support Library 写的一个**极度简陋的门面包装类**，本意是想让开发者用类似 `java.io.File` 的手感去操作 SAF，结果造出了一个性能灾难：

1. **恐怖的 N+1 次 Binder 跨进程查询**
   `DocumentFile.listFiles()` 拿到子节点列表后，只是把每个子 `Uri` 包成了一个对象。紧接着你调用 `file.name`、`file.isDirectory`、`file.length()`、`file.lastModified()`——**每调一个属性，它都会重新发起一次完整的 `ContentResolver.query(...)` Binder 跨进程通信！**
   最离谱的是 `dir.findFile("foo.txt")`：它底层直接调 `listFiles()`，然后一个一个对子文件跨进程查 `getName()` 直到匹配为止。一个目录里如果有 500 个文件，找一个文件能触发上千次 IPC，卡顿几秒毫不稀奇。
   而你自己写的 `UriPathUtil.findChild` 只用 **1 次**带 `projection` 的 `query` 就把 `ID / NAME / MIME` 全读出来了，性能完全不是一个量级。
2. **`fromTreeUri` 的语义陷阱**
   就像前面对过源码的那样，`DocumentFile.fromTreeUri(context, subDirUri)` 内部无脑用 `getTreeDocumentId`，会把子目录强行还原成根目录；它也没提供任何缓存或并发防重名创建（`(1)`）机制。

---

### 二、为什么底层的 SAF（`DocumentsContract`）本身也这么反直觉？

就算绕开 `DocumentFile` 直接用 `DocumentsContract`，你还是会觉得处处别扭——根本原因在于 **Android 拿“关系型数据库表格接口”硬套成“树形文件系统”**：

1. **历史架构借壳：`ContentProvider` 原本是给通讯录/SQLite 设计的**
   Android 4.4 引入 SAF 时，为了同时兼容本地存储和第三方云盘（Google Drive、OneDrive、下载管理器等“虚拟文件”），没有在 Linux 内核文件系统层做统一抽象，而是直接复用了 Android 现成的跨进程数据接口 `ContentProvider`（`query` / `Cursor` / `insert` / `delete`）。
   于是本来一行 `File(root, "a/b/c")` 就能表达的路径，变成了必须一级一级查表、拿 `documentId`、再拼下一级 `childrenUri` 的苦力活。
2. **不透明的 `documentId`**
   因为要兼容云盘，SAF 规定 `documentId` 是不透明字符串（本地存储恰好长成 `primary:a/b/c`，但 Google Drive 可能是随机哈希 `1Ax9F...`）。所以协议里**根本没有 `resolveRelativePath("a/b/c")` 或 `mkdirs("a/b/c")` 这种接口**，你只能老老实实自己写循环一层一层查、一层一层建。
3. **跨进程权限模型（User-space IPC）**
   用户选完目录后，你的 App 进程其实**并没有**拿到内核级的文件夹读写权限；真正有权限的是系统进程 `ExternalStorageProvider`。你每次读目录、建文件，都是在通过 Binder 拜托 `ExternalStorageProvider` 替你干活，然后再把 `FileDescriptor` 跨进程传回给你。

---

### 三、为什么 iOS 没有这个问题？

iOS 从一开始就是**在操作系统内核层（Sandbox / Kernel VFS）**解决“沙盒隔离 + 外部目录授权”的，而不是在用户态拿 `ContentProvider` 硬拼：

1. **内核级沙盒令牌（Sandbox Extension），而不是跨进程代理**
   在 iOS 上，用户通过系统选择器挑了一个外部文件夹后，系统直接给你的就是一条真实的本地 `file://` **`NSURL`**。
   你调用 `url.startAccessingSecurityScopedResource()` 时，是**直接向操作系统内核申请了一张临时通行证（Sandbox Extension）**挂在当前 App 进程上。
   通行证一激活，你自己的进程就能直接用标准的 POSIX / `FileManager` 去操作那个目录：
   * 拼子路径：`url.appendingPathComponent("a/b/c")`（0 次 IPC，纯内存拼接）
   * 递归建目录：`createDirectory(at: ..., withIntermediateDirectories: true)`（1 次系统调用直接搞定）
   * 查大小、判存在、读写流：全部走原生文件 I/O，**没有 Cursor、没有 Binder IPC、没有 `documentId` 映射、也没有 `DocumentFile` 这种畸形包装**。
2. **那 iOS 怎么兼容 Google Drive / iCloud 等云盘？**
   Apple（iOS 11+）做了一套 **File Provider（`NSFileProviderExtension`）** + 系统守护进程 `fileproviderd`，把云盘目录直接**虚拟映射进了本地文件系统**（类似按需下载的占位文件）。所以对 App 来说，哪怕用户选的是 iCloud Drive 或第三方云盘里的文件夹，拿到的依然是一条普通 `file://` `NSURL`，照样用 `FileManager` 直接访问，脏活累活全由系统守护进程在底层同步和按需拉取了。

---

### 四、客观对比：iOS 有自己的坑吗？（给你未来写 KMP `iosMain` 提前排雷）

iOS 的开发体验和性能确实比 Android SAF 舒服太多，但也不是 100% 零心智负担，将来你写 `iosMain` 时主要注意这 3 点（比 Android 简单得多）：

1. **`startAccessingSecurityScopedResource()` 必须配对 `stopAccessing...`**：内核给单个进程同时持有的活跃沙盒扩展数量是有上限的，用完（或离开作用域）记得在 `defer` 里释放。
2. **持久化靠 `Bookmark Data` 而不是 `url.absoluteString`**：把 `NSURL` 的字符串存进数据库，App 重启后再读出来是没有权限的；必须把 `url.bookmarkData(...)` 生成的二进制（转 Base64 存进你现在的 `UriStr`）持久化，下次启动通过 `URL(resolvingBookmarkData: ...)` 还原出带权限的 `NSURL`。
3. **云端/共享目录需要包一层 `NSFileCoordinator`**：如果读写的是 iCloud Drive 或第三方 File Provider 里的文件，用 `NSFileCoordinator` 包一下读写块，系统会自动帮你处理云端文件还没下载到本地时的阻塞等待和并发冲突。

---

### 总结
Android 这块确实算得上是**“机制设计得很妥协，上层封装 `DocumentFile` 又写得很敷衍”**。
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Q: 我怎么感觉 Android 的这块 DocumentFile 写得不太好啊…… 复杂、不直观，效率低，还有这么多坑。是真的这样，还是因为我不懂背后的精妙？为啥 IOS 没有这个问题"
   open=true
   content=body
%}

## 为何 Android 对此不改进？

{% capture body %}
<div markdown="1">
说实话，**还真就没有做底层革命性的改进**，Google 对这件事的态度基本就是“半放弃优化 + 引导你别这么用”。

### 1. `DocumentFile` 官方自己都劝退了
你打开 `DocumentFile.java` 的源码，类注释里 Google 自己直接写着免责声明：
> *"it has substantial overhead. For optimal performance and a richer feature set, use the `DocumentsContract` methods and constants directly."*（它有巨大的开销；想要最佳性能和更丰富的功能，请直接使用 `DocumentsContract`）。

看下 Jetpack `documentfile` 的更新记录就更直观了：
* **`1.0.1`** 修了一个深层 Tree URI 被截断的 Bug；
* 到 **2025 年 5 月才出的 `1.1.0`**，主要改动也只是加上了 JSpecify 空安全注解和改改文档注释。
至于 N+1 次 Binder 跨进程查询的架构硬伤，**十年来压根没动过**。

---

### 2. 为什么 Android 宁愿让它一直烂着，也不彻底重做 SAF？

核心原因有三个，既有技术债，也有产品策略考量：

1. **历史兼容包袱太重**：
   `DocumentsProvider` 是一套开放给所有第三方 App（Google Drive、OneDrive、各手机厂商文件管理器、OTG U盘插件）实现的接口协议。只要系统底层改接口协议，老 Provider 就会失效，所以只能一直沿用 `ContentProvider` 这套基于游标的 IPC 协议。
2. **Google 这几年的真正重心根本不在 SAF 目录树**：
   从 Android 11 到 Android 15/16，Google 在存储上的战略其实是**“尽量不让普通 App 去操作公共目录树”**：
   * 选图片/视频 -> 推 **Photo Picker**（系统照片选择器，连存储权限都不用要，还能直接选 Google Photos 云端照片）；
   * 媒体库 -> 推 **MediaStore**（结构化扁平表，不需要目录树）；
   * 自己的结构化数据 -> 强烈建议放 **App 私有目录**（`filesDir`，原生 `File` API 满血速度）；
   * 真要做全盘文件管理 -> 给你开 **`MANAGE_EXTERNAL_STORAGE`** 特殊权限（底层靠 FUSE 直接走原生 `File` API），但 Play 商店审核卡得死死的，只放行极少数文件管理器和备份工具。
3. **你的场景刚好落在了官方“没重点照顾”的夹缝里**：
   像你这样既想要**用户能在外部目录直观看到/备份整理好的多层子目录**，又不希望因为申请 `MANAGE_EXTERNAL_STORAGE` 被应用商店拒审，于是只能用 `ACTION_OPEN_DOCUMENT_TREE` + SAF。
   在 Google 眼里，只有极少数 App 会重度用 Tree URI 建多层子目录，所以他们懒得大动干戈去优化 SAF 协议，只把 `DocumentsContract` 丢出来让你自己封装。

---

### 总结
所以你的感受一点没错——**不是你没理解它的精妙，而是这块在 Android 上确实是一块没人愿意动手术的历史遗留债**。好消息是，你已经踩过了里面最深的坑，手里这套 `UriPathUtil`（带 `projection` 单次查询 + 分级缓存 + 锁 + 重名自愈）基本上就是 Android SAF 领域能写出的最优解了。
</div>
{% endcapture %}

{% include component/fold.html
   type="note"
   summary="Q: 难道 Android 后续版本就没有改进了吗…… 一直用这么差的实现未免太不负责了"
   open=true
   content=body
%}

## 封装的 SafTreePathUtil

见: [SafTreePathUtil.kt](https://github.com/fseasy/imlog-android/blob/68239849d0c59483b5255c1354dd8a3ecff607bf/app/src/main/kotlin/top/fseasy/imlog/data/util/io/SafTreePathUtil.kt)