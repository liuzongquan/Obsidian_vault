---
title: "Linus用Claude Code改Linux内核，大神也没兜住代码里的Bug"
source: "AI前线"
category: "人工智能"
score: 84
published: "2026-10-17T12:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668587&idx=1&sn=e60d007b5ac18b783c497d20a409cdc8"
tags: ["Linus Torvalds", "Claude Code", "Linux内核补丁"]
---

# Linus用Claude Code改Linux内核，大神也没兜住代码里的Bug

Linus用Claude Code编写Linux页面缓存修复补丁，基准测试读取吞吐量提升23倍，但审查者发现竞争条件bug。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668587&idx=1&sn=e60d007b5ac18b783c497d20a409cdc8)

## 内容

AI前线 2026-10-17 12:30 河北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ac6a742&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm6uWRkjaxVtcibJIbGibo7yH15WQbEesgnKfx0bmtyL6HAiaRt06NibY6QicLCMuCf75icjgrKjJYTFxVWWkLXRYoiaTb9JKMfbEUEAJk%2F0%3Fwx_fmt%3Djpeg)

Linus Torvalds 使用 Claude Code 编写 Linux 页面缓存修复补丁，在一项基准测试中将读取吞吐量提升了 23 倍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ae674ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm5HazAqOTIlq1VcSJC7KswlibSJ0ibyo1LiclS7LqTmQPqxh028XtBrOQmjBay51lzUZFknP3MBASa1Qtb9icUPb2z64OFDdwbeknU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

编译 | Tina

Linus Torvalds 使用 Claude Code 编写 Linux 页面缓存修复补丁，在一项基准测试中将读取吞吐量提升了 23 倍。不过，补丁尚未合入，人类内核审查者就凭借专业直觉，揪出了连 AI 和大神都没能发现的 bug。这再次证明，人类代码审查依然是不可或缺的最终防线。

Linux 的创造者、长期担任首席维护者的 Linus Torvalds 借助 Anthropic 的 Claude Code，着手解决一个困扰开发者两年多的内核性能问题。

周二，他提交了一组包含 10 个补丁的系列。在 Ryzen Threadripper 上运行的合成基准测试中，这组补丁将读取吞吐量提升了 23 倍。

Torvalds 曾花 18 个月运行自己编写的一版有缺陷的修复代码，试图解决页面缓存中的引用计数瓶颈；其他开发者提出的方案也遇到了问题。新补丁从常见的缓冲读取路径中移除了 folio 引用计数操作。不过，Torvalds 提醒说，在真实工作负载中，性能提升会小得多。

在后续审查中，维护者发现补丁存在一个竞争条件。

Kiryl Shutsemau 指出，在 `filemap_read_rcu_batch()` 中，如果 folio 被替换后文件大小（`i_size`）又随之扩展，读取路径就可能把文件中尚未写入的数据返回给用户程序。审查者也对补丁的内存回收机制提出质疑。Torvalds 已将后续开发工作交给 Shutsemau；他此前也研究过这个瓶颈。

用更通俗的话说，读取文件时，内核负责保存这段数据的内存页刚好被换掉，文件大小又紧接着扩展。两件事交错发生后，读取代码可能把文件中新扩出的、实际还没写入内容的部分，当成有效数据交给应用程序。只有这些操作恰好按这个顺序撞在一起时，问题才会出现。

这种由于多线程并发时序不当而导致程序可能产生错误行为的竞争条件，本身就是一种经典的软件 bug。

据 Hardware Busters 报道，在 Torvalds 的 Core i7-8565U 笔记本电脑上进行的 8 线程测试中，跨核加载 HITM 事件里有 99.92% 与 folio 引用计数争用有关。这个瓶颈于 2024 年由 Oracle 工程师 Matthew Wilcox 提出。他长期参与 Linux 内核内存管理开发；问题是在一个客户的工作负载中暴露出来的。

Claude Code 编写补丁

此前，Linux 创始人 Linus Torvalds 曾公开痛批过那些夸大 AI 作用的言论。他当时直言：“每当我看到有人吹嘘‘我们 99% 的代码都是 AI 写的’，我真的会生气。因为我敢打包票，这帮人的代码 100% 都是靠编译器生成的，但他们却从来不这么说。”

然而有趣的是，这位对 AI 泡沫保持高度清醒的开源教主，最近自己也开始动手做实验了。

周日，Phoronix 的 Michael Larabel 发现 Torvalds 的代码树中出现了一个名为 `noref-filemap-read-with-llm` 的实验分支。要知道，Torvalds 的代码树里极少保留主开发分支（Mainline）以外的内容。

这组基于 Linux 7.3-rc6 的补丁一共包含 8 个提交（Commits），并在提交记录中坦白、清晰地标注了 Anthropic 旗下的开发者工具 Claude Code 参与的具体工作。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9df4f1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNj8LqoiaV4SqCzKRaNePJwfUaymmAD3yGd3KraQNSPGxaM0HnQUrqrVY56T2MOaYL37lWKvTK5Uqa9kzdxf5GHKayJheGO6ES90%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D1)

根据 Torvalds 的说法，这组补丁的代码、测试程序，甚至提交前的初步审查工作，都是 Claude Code 在他的指导下完成的。性能测量则由他在自己的机器上进行。

也就是说，尽管这组补丁在提交前通过了 AI 的自查与审查，但其中隐藏的竞争条件 Bug，最终依然是在合入主分支前，被社区里的人类维护者给揪了出来。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a18b90c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNj6O41e6UC6qUC4CXnicWnricR499hXC8AwjYtiahtsNxZvLw4VYbWsBfbtkX8y4TJdKh8IcicjIULcuTbOeI9JquGNky6kViaTqvAY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D2)

这组补丁解决的是一个棘手的内核并发问题。

此前的优化方案试图在“不持有 folio 引用”的情况下直接复制数据，并在复制完成后再检查数据的有效性。但这种做法留下了隐患，极易在内存回收和替换操作时触发竞争条件（Race Condition）。

为了彻底解决这个漏洞，后续演进的 rcu-free-v3 系列（共包含 10 个补丁）引入了全新的 PG\_rcu\_free 标志和 RCU 延迟回收机制。只要数据复制过程中没有触发缺页异常，该机制就能在数据向用户空间复制期间，为 folio 提供极其安全的保护。

在 Claude Code 的协助下，这组补丁展现出了令人惊叹的性能优化幅度。

* **在 Linus 的笔记本上（8 线程测试）：** 最初的 8 个补丁几乎让吞吐量飙升至原来的 **3 倍**（从每秒 1000 万次读取提高到最高 3300 万次），每次读取消耗的内核周期也从约 2950 降至 725。
* **在 64 线程 Threadripper 上（严重争用测试）：** 吞吐量从每秒 1330 万次读取跃升至 **3.04 亿次**，每次读取消耗的 CPU 周期更是从近 2 万骤降至 735。

然而，如此激进的性能提升并非没有代价。

第一版实现中的延迟回收机制，会在某个 CPU 排队等待的页面超过 1024 个时强制触发一次加速宽限期。Hardware Busters 对此作了报道。向尚未映射的用户页面读取数据时，也会额外触发一次缺页异常，然后才回退到现有路径。这使得单线程读取 16 字节数据的开销从约 4150 个周期升至 6550 个周期。目前还不清楚这一性能退化是否会在 `rcu-free-v3` 中继续存在。

大佬过招：内存回收设计的交锋

Wilcox 对新的 `PG_rcu_free` 标志提出质疑，建议改用页面类型，并在 RCU 宽限期过后回收不活跃链表中的 folio。

Torvalds 否决了这两种方案。他认为，必须趁 folio 仍可映射到用户空间时设置该标志；而只从不活跃链表回收 folio，则无法覆盖 truncate 和打洞操作。随后，Shutsemau 建议将该标志限制在 64 位系统上。Arm 工程师、Linux 内存管理维护者 David Hildenbrand 支持这一方案。

而在关键函数 filemap\_read\_rcu\_batch() 中，Shutsemau 进一步拆解了他发现的那个竞争条件（Race Condition）隐患：

在无引用的 RCU 读取路径中，原补丁的逻辑是先获取当前的 folio，然后再去读取文件的大小（i\_size）。

Shutsemau 指出，这里存在一个致命的时间差：当一个旧的 folio 被驱逐并替换为一个全新的 folio 后，如果另一个进程恰好在此时扩展了文件大小（i\_size）。此时，读取路径依然在使用已经被替换掉的旧 folio 的快照信息，但在计算读取边界时，却采用了新扩展出来的 i\_size。这就导致读取代码会错误地“越界”读到该文件新扩展出的、实际在磁盘和内存中都尚未写入有效数据的空白区域，直接将“尚未写入的数据”返回给了用户程序。

为了消除这一时序隐患，Torvalds 提出了明确的重构方向：必须改变执行顺序，将文件大小（i\_size）的读取操作提前，并在随后将 folio 的有效性检查与边界逻辑进行合并合并。Shutsemau 随后完全采纳了这一改进思路，并将这一逻辑顺利纳入了修订版补丁中。

参考链接：

<https://www.phoronix.com/news/Linus-Torvalds-Claude-Code>

<https://thenewstack.io/torvalds-claude-code-kernel/>

声明：本文为 InfoQ 编译，不代表平台观点，也不构成投资建议，未经许可禁止转载。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=21864b0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhLLZnAbUwNhLSIh1ZduDjRDsU8OGQRmwBscMG7ZHucztXRKWAnNP0CUNKw8iaicn4SeFxlwNS07wa4gf3OQKrj0ic3XMmkaZN9GdIOALYlPC70%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D3)

****![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d52c6678&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6GqibGbLF4QLwupRK0rpDia7ehT8gA7TayiarEJ86HwWd00rMicRuuHBaicZtMkXodB6ZZIUaVrP155tGmKPrC3xLS7ursfyQlaYhc%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6) 会议推荐****

QCon 全球软件开发大会·2026（上海站）将于 10 月 22 日—24 日举办。本届大会聚焦 Harness AI 时代的工程实践，从「构建 AI」到「驾驭 AI」，围绕 AI Native 架构、Agent Runtime、AI Infra、Agent 安全与可观测、Loop Engineering、具身智能与世界模型等热门技术方向，邀请全球技术社区与产业一线实践者，共同分享 AI Native 时代最具价值的工程经验。查看更多详情可扫码或联系票务经理 18514549229 进行咨询。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a460c78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4cYHJ5EIpEAAYHsAlhR94Gu8WnYZiachJoATRCYx5tZS8LncahDibowwOoicr8a5qQ3rwLVMeW4GtOpSPCPqJibkIwr6B6h5bbygA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D15)

##### 今日荐文

[谷歌要端掉具身研发流水线？Gemini 4包干数据标注、物理仿真、真机控制和评估](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668544&idx=1&sn=b3c9ab4042291a9e1177a7990dc8f460&scene=21#wechat_redirect)

[空中翻转、倒挂悬停、0.81秒破百！特斯拉二代Roadster超跑惊艳亮相，搭载SpaceX推进器](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668457&idx=1&sn=14fb75d8fc9e07f08a678a4fbcf46f21&scene=21#wechat_redirect)

[黄仁勋谈中国 AI 公司：算力越缺，越逼着他们把架构做到极致](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668393&idx=1&sn=6985e0e7e56c8102274e28ccdadc8335&scene=21#wechat_redirect)

[刚刚，千问办公杀入电商经营！3万开店成本压至几百元，一个Agent接管多平台生意](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668367&idx=1&sn=8582020e055aa13013389c6236e265dd&scene=21#wechat_redirect)

[刚刚，谷歌Gemini 4全面开火：API限时半价、缓存直降95%，自建仿真教会机器人连中7球](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668357&idx=1&sn=1484d4a849adef1aaa4f2baf97203f91&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=36a2238b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247668587%26idx%3D1%26sn%3De60d007b5ac18b783c497d20a409cdc8)
