---
title: "Anthropic 详解 Claude 记忆：笔记、Dreaming 与 Wiki"
source: "AINLP"
category: "人工智能"
score: 84
published: "2026-11-09T11:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456664&idx=1&sn=71bfd3f5ea3f7a2c8e43be8b47b02500"
tags: ["Claude 记忆", "Dreaming", "智能体记忆"]
---

# Anthropic 详解 Claude 记忆：笔记、Dreaming 与 Wiki

媒体翻译 Anthropic 工程长文，介绍 Claude 用记忆笔记、Dreaming 离线整理与分层组织来跨会话保留并纠错记忆。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456664&idx=1&sn=71bfd3f5ea3f7a2c8e43be8b47b02500)

## 内容

NLPer 2026-11-09 11:23 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a98d19d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvlvTiceVOwXsRumhEMCuVWZO3De1V66nkSK6q6kS59EegfF0U56mV1fa2akgu5scO3L2hzUddg1T43ZzOyx57ic6vhTDUvVHyxOA%2F0%3Fwx_fmt%3Djpeg)

经验怎样留到下一次

Anthropic 这篇工程长文讨论了 Claude 怎样留下经验、纠正记忆，并通过分层组织和离线计算让后续任务更容易找到所需知识。以下是全文翻译。

![智能体记忆的组成](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d41391b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvkQeLdgKWRKgaib0QhL4ebvJ6aMXGdic6QicQgyaopu2icwRlerVYlL3yy0kbo6ibeh03icdQQv0xlwxgt6txkneibECrT1lZCElcIhog%2F640%3Ffrom%3Dappmsg)

智能体记忆的组成

索伦·克尔凯郭尔曾写道，人生只能回头理解，却必须向前生活。我们在为 AI 智能体设计记忆时，也遇到了类似的两难。

人类在生活过程中，会不断把经历编码成记忆。海马体在其中发挥着核心作用：它实时捕捉经历，让记忆迅速形成，并能立即被调用。但只有一部分经历会被巩固为长期知识。

这类巩固似乎有很大一部分发生在大脑“离线”时。当我们睡觉或安静休息时，海马体会重放近期经历。研究认为，这个过程会逐步提炼这些经历，并将其整合进新皮质——我们通常所说的大部分知识都存储在那里。

智能体记忆也可以采用类似的分工。智能体的大量工作会留在日志或会话记录中。Letta 和加州大学伯克利分校的研究者提出了睡眠时间计算（sleep-time compute）：让模型利用两次交互之间的空闲时间，重新组织已有上下文。同样的思路也能帮助智能体整理记忆：回顾日志，修正错误，生成新的笔记和知识表示。这个过程通常被称为“做梦”（dreaming），见图 1。

我们发现，dreaming 是帮助 Claude 建立有效记忆的一种实用工具。本文将分享我们对智能体记忆的理解，介绍我们用于探索智能体记忆的多项评估，其中包括 dreaming，并说明各个组件如何帮助组织记忆。

![图一：Claude 可以通过 dreaming 组织记忆。这既可以纠正错误、创建笔记和构建新的记忆表示，也可以调整哪些内容会预先载入后续会话。](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b69acc0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvne2IoscvlfC4hg4J1FshklibX7DDSZrfuSZlBPtbKWLutawia2ibia13JcqNvE6ogaRSK65Gwe0CpDXetEDicfyvnYgVGiaXB1GNRNo%2F640%3Ffrom%3Dappmsg)

图一：Claude 可以通过 dreaming 组织记忆。这既可以纠正错误、创建笔记和构建新的记忆表示，也可以调整哪些内容会预先载入后续会话。

### 记忆笔记

这里的“智能体记忆”，指 Claude 从经历中获得的知识，包括与用户的交互和被分配的任务。这些知识以日后可以读取的上下文形式保存，跨会话保留下来。它不包括模型学习或管理上下文的其他方式，例如权重变化（权重是在训练中确定的内部参数）、上下文学习（在单次对话中获得知识），以及上下文压缩（compaction，即 Claude 生成摘要来替代较早的对话轮次，从而能在新的上下文窗口中继续工作）。

在人脑中，一段经历发生之前、期间或之后释放的化学信号，可以把这段记忆标记为重要。相比未被标记的记忆，这类记忆往往会在离线期间被更频繁地重放。这个称为重放的过程，有助于将它们稳定下来，并整合进长期记忆。

类似地，Claude 可以在重要事件发生时，就在会话日志中为其打上标记，方便之后查找；也可以把它们写入记忆存储，例如一个存放记忆笔记的文件夹，见图 2。但在还不知道接下来会发生什么时，Claude 怎么判断当下什么才重要？

![图二：Claude 可以把笔记写入记忆。](https://wechat2rss.bestblogs.dev/img-proxy/?k=08b7a007&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvlr0Y9bgtVpB4nxperHKJClQ6OXsvQuia1ytwjVmQfazpsibsibT1U4j9riaLNkfibZ0DiaSEmxafMDyfqA3m0zibenYohrXicFAVnwn9Y%2F640%3Ffrom%3Dappmsg)

图二：Claude 可以把笔记写入记忆。

### 记忆可以是对未来需求的预测

记忆有时是一种预测。智能体写下一条规则，就是在预测这条规则所描述的模式以后还会有用。例如，记下一项已经验证的事实，就是预测未来某次会话中的智能体会希望直接依赖它，而不必再次检查。随着时间推移，Claude 在做这类预测时已经进步了很多。

以持续学习基准 Continual Learning Bench（CL-Bench）1.0 中的一项任务为例。这个基准衡量智能体利用记忆处理长时程任务的能力。其中一项任务要求 Claude 查询数据库，回答一系列问题。Claude 作答后，会被告知正确解法，并可以写下记忆，帮助自己回答后续问题。

在这里，记忆可以支持一个学习闭环。如果 Claude 答错了，它可以记录失败，提出出错原因的假设，验证这些假设，再把发现整理成指导未来作答的规则。

我们通过 Claude Managed Agents 运行了这项 CL-Bench 1.0 任务。Claude 每回答一题都会开启一个全新会话，只有一项例外：它可以从跨会话保留的记忆目录中读取文件。

不同模型建立自身学习闭环的能力有所不同。Claude Sonnet 4.6 做到的只是提出答错原因的假设。它的记忆目录里散落着一些文件，每个文件都列出了几条未经验证的猜测。

![图三：CL-Bench 数据库任务中，不同模型使用记忆与无状态基线的对比。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cc927e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlN2siaC8FEmPepuV4EGj2iaCoZuRf6W5ic9cjzuH6Q5YicK6rEPcq4hR4WlJh4ibFGXDWB5nMlJkGtQTZEJVGIOn09s62elwCLVZJA%2F640%3Ffrom%3Dappmsg)

图三：CL-Bench 数据库任务中，不同模型使用记忆与无状态基线的对比。

Claude Opus 4.7 把笔记整理成了一份参考文档，并开始标记哪些事实已经检查过，哪些还未确认。Claude Sonnet 5 会在评分器检查答案后，把每个答案标记为已确认；如果答错了，则写下更正。

在这些模型中，Claude Opus 5 最先完成了闭环。它的大部分条目都包含一条规则，以及它如何知道这条规则成立；还包括之前问题的答案，以及对一路发现的陷阱给出的明确提醒，见图 3。

与 Opus 5 一样，Claude Opus 5.5 和 Claude Sonnet 5.5 也都完成了闭环，通过记忆保存已经验证的规则，以便更好地回答后续问题。使用记忆时，这两个模型的得分与 Opus 5 大致相同，不过在不使用记忆的基线中，它们的表现略好一些。

### Claude 已经学会判断什么值得记

我们还通过《宝可梦 红》评估了 Claude 的能力。这个游戏要求 Claude 应对复杂的长时程任务，可以用来检验它对哪些内容应存入记忆的判断。每次运行开始时，我们都会给模型一个记忆文件夹，让它边玩边读写，见图 4。

我们分别取了 Claude Sonnet 3.7 和 Claude Fable 5 的一次运行，在两者都进行到约 1 万步时，对比了它们的记忆文件夹。我们注意到，一个关键差异在于各自认为什么值得记。Sonnet 3.7 假定一切都可能重要，于是不加区分地写入记忆。它的记忆文件夹像一份遭遇档案，往往会为打过的每场战斗、找到的每件物品和遇到的每个非玩家角色分别创建文件。最终，Sonnet 3.7 在 225 个文件夹中写下 413 份记忆文件，并获得了一枚徽章。徽章用来标记玩家在游戏中的进度。

相比之下，Fable 5 在两个文件夹里写下九个文件，外加一个名为 `global.md` 的顶层文件，并获得了四枚徽章。

![图四：Sonnet 3.7 与 Fable 5 玩《宝可梦》时的记忆目录。](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb155368&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnlCgyxEHHG9ibYKP8VBIqNibGHibNkz8hgQX8RHBteoZZUANAUniaPyMlMgzriaDWjEPXKNbFxt3kqOsic7eKDiaWGAUxPKzYp2ZT06M%2F640%3Ffrom%3Dappmsg)

图四：Sonnet 3.7 与 Fable 5 玩《宝可梦》时的记忆目录。

Sonnet 3.7 的做法之所以有问题，主要是因为《宝可梦》的游戏状态一直在变化，它详细记录的内容也就不断过时。结果是，随着游戏推进，Claude 不得不花越来越多的时间和资源梳理记忆，而不是玩游戏。例如，在约第 1 万步时，Sonnet 3.7 开始创建第四个存放“主记忆”文件的文件夹。接下来的 17 步中，它创建了 6 个文件、删除了另外 9 个，却没有在游戏中执行任何动作。

Fable 5 则用记忆来保存游戏没有直接告诉它的内容。Sonnet 3.7 写进记忆的一些信息，例如玩家有多少钱、在地图上的什么位置，每一轮都能直接从屏幕上看到，存下来是多余的。相比之下，策略、计划和已经检验的规则，只有 Claude 自己推导出来才会存在；如果不写下来，这些内容就会消失。

Fable 5 因此按这样的思路组织记忆。它把 `global.md` 当作仪表盘，存放当前目标、预先写好的道馆攻略计划，以及模型自己制定的记忆使用规则。道馆是赢得徽章的挑战。`locations` 文件夹保存特定路线的行进计划，`gameplay` 文件夹则根据学到的游戏机制保存策略。例如，在连续七个精灵球都没能捉住鲤鱼王——最容易捕捉的宝可梦之一——之后，Claude 写道：“如果连续 3 个以上的球都失败了，就改变操作时机，在菜单操作之间插入额外的‘等待’按键——这样做之后立刻就捉到了。”

尽管记忆文件夹小得多，Fable 5 在游戏中的进展却远超过 Sonnet 3.7。Opus 5.5 也采用了类似方式：它只保留一个小型记忆笔记文件夹，记录当前目标和下一步行动，边玩边重写笔记，并最终通关。

### 引导 Claude 写记忆

我们发现，告诉 Claude 记忆用来做什么是有帮助的，但不必规定它该怎样使用。在 CL-Bench 中，我们只是告诉 Claude，有一个记忆文件夹可用。这样的宽泛指导，就足以让 Opus 4.7 和 Opus 5 有效使用记忆，并明显提升两者的表现，见图 3。

我们也测试了为模型制定具体规则，规定应该把什么写入记忆，每次测试只增加一条规则。我们比较了每条规则下模型从记忆中获得的提升，以及没有该规则时的提升。当规则被设为“只记录失败”时，Opus 5 和 Opus 4.7 都失去了记忆原本带来的大部分性能增益，见图 5 右。对更强的模型来说，让它们自由判断哪些内容重要，比事先设定固定规则更有效；这些规则甚至可能削弱表现。

![图五：左侧为 Sonnet 4.6 在 CL-Bench 数据库任务中的表现，对比了是否通过提示词引导记忆使用；右侧为要求“只记录失败”后，各模型从记忆中获得的增益变化。](https://wechat2rss.bestblogs.dev/img-proxy/?k=eecb4258&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvn5t46fIicKbhb5Dm9XpXH7N3ZoWaMKMujfADvhz4IcRwiciaozJs8ialZHIs8zzvUTXQrFAW2fUUNVBeuhszLIACCqLKtjvjQdGaw%2F640%3Ffrom%3Dappmsg)

图五：左侧为 Sonnet 4.6 在 CL-Bench 数据库任务中的表现，对比了是否通过提示词引导记忆使用；右侧为要求“只记录失败”后，各模型从记忆中获得的增益变化。

我们还注意到，引导对较旧模型的帮助最大。例如，Sonnet 4.6 经常不读取记忆目录中的文件，也不验证自己关于答案为何出错的假设。

在这种情况下，提示 Claude 在回答前先读记忆文件，再明确验证自己的假设，几乎让它的基准得分翻了一倍，见图 5 左。Sonnet 5 会自行这样做。即使没有提示，它也会在十次作答中的九次先读取记忆。相比之下，Sonnet 4.6 这样做的频率不到一半。

对于前沿 Claude 模型，我们通常只给出简单指导：在人提出要求，或者有内容明显值得记住时，创建记忆笔记。具体判断则交给 Claude。

### Dreaming 可以纠正记忆

Claude 会根据自己对会话中重要信息的判断来写入记忆。因此，一份从一开始就写错的笔记，或者随环境变化而逐渐偏离实际的笔记，可能在后续会话中被 Claude 读取并信任。

Dreaming 让 Claude 能把笔记与原始会话记录对照检验，见图 6。我们在通过 Managed Agents 玩《宝可梦》时看到了一个正面例子。当时，Claude 挂载了一个用来存放记忆的目录。

![图六：Dreaming 可以纠正记忆中的错误。](https://wechat2rss.bestblogs.dev/img-proxy/?k=79f319d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkZ60CqehsLM4HVjBj6AAHx58U6W7Zib8SpElpNon0k2ic2VicZlSRlQPXUicwSnicBMdGE6XJBoPMJJ5ZF4nQkibAqfPA6v34NOwNdg%2F640%3Ffrom%3Dappmsg)

图六：Dreaming 可以纠正记忆中的错误。

在游戏的一段流程中，玩家必须穿过月见山。这个洞穴系统的入口在地图西侧，出口在东侧。入口附近有个陷阱：一道只能单向跳下的台阶，跳下去就会回到来时的道路，而且没有明显的办法爬回去。Claude 把山洞入口处的宝可梦中心当作地标。因此，它会不会跳下台阶，取决于它认为宝可梦中心位于山的哪一侧。

有一次，Claude 错把宝可梦中心记在了东侧。走出中心后，它宣布“月见山已经在我身后了”，并更新笔记：“月见山，已完成。”但月见山并不在它身后。几个动作后，Claude 跳下台阶，落回了来时的道路，见图 7。它的导航工具没有显示这次跳落，因此 Claude 得出结论：“我往西走过头了”，并认为自己此前一直都在正确的一侧。事实并非如此。

![图七：一条修正后的记忆笔记，改变了《宝可梦》中的结果。使用未修正笔记时，Claude 说“月见山已经在我身后了”，朝下一座城市出发，最终回到了来时的道路。经过 dreaming 修正笔记后，它说“现在我需要找到月见山的洞穴入口重新进去”，于是返回了洞穴。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a90c46e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnuYiakSl4QibJ4daic8eJ0UpCzNYYy4HXONibhXp0d8xTiac34HjicF5iabqr9uzJ9ZfyaEYo8cueNpyEZYIDgkag6nGmbxq6hssFxWQ%2F640%3Ffrom%3Dappmsg)

图七：一条修正后的记忆笔记，改变了《宝可梦》中的结果。使用未修正笔记时，Claude 说“月见山已经在我身后了”，朝下一座城市出发，最终回到了来时的道路。经过 dreaming 修正笔记后，它说“现在我需要找到月见山的洞穴入口重新进去”，于是返回了洞穴。

随后，我们测试 dreaming 能否帮助 Claude 避开这个陷阱。我们对那个记错宝可梦中心位置的记忆文件夹运行了 dreaming：Claude 把笔记与会话记录进行核对，发现错误，并重写笔记。会话记录为 Claude 提供了可以验证记忆的真实依据。记忆笔记被修正后，Claude 直接返回月见山，最终到达了华蓝市。

在笔记未修正的那次运行中，Claude 三次掉回之前的道路。第三次失败后，它似乎准备放弃，写道：“我打算停下来，不再一直循环。”我们的运行设置自动回复，要求它继续。于是它一路返回了山前的尼比市，想在那里治疗和补充物资。这次运行结束时，Claude 始终没能抵达华蓝市。

![图八：Dreaming 修正记忆后，Claude 返回洞穴并到达下一座城市。使用未修正笔记的运行（Raw memory）始终没能穿过山，完全不使用记忆的运行也同样如此。](https://wechat2rss.bestblogs.dev/img-proxy/?k=75076053&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmj0g9AyKP25HF5603wLGFvdibicEckWKpEcIF9VrjTFlia1YLPre7PVFF9qJlz4XibYiaeHiaVVg6ck770ibGPLD5LhXurAGmwe0cwxE%2F640%3Ffrom%3Dappmsg)

图八：Dreaming 修正记忆后，Claude 返回洞穴并到达下一座城市。使用未修正笔记的运行（Raw memory）始终没能穿过山，完全不使用记忆的运行也同样如此。

### Dreaming 可以构建新的记忆表示

借助 dreaming，Claude 可以构建便于查阅记忆的表示形式，见图 9。其中一种叫作 wiki：它是一组由 Claude 编写和维护的页面，把 Claude 对某个主题的认识汇集起来，并链接到其他笔记。这些链接实际上为 Claude 提供了一张地图，让它能够梳理记忆，并在需要时高效定位。

![图九：Dreaming 可以构建记忆表示。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d83e5dac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvknia8icqib0hTh7u76pQoCeicmdlFkD0uiaicAWlfdeXDz0e8BG8qJicmWJFA4gomUyG23yGC9F86noFq2MDKP4juDjhCY34icb02uVCo%2F640%3Ffrom%3Dappmsg)

图九：Dreaming 可以构建记忆表示。

Wiki 这样的表示形式，可以帮助 Claude 在不断增长的知识库中穿行。我们用软件公司 Stainless 的内部文档语料，探索了 wiki 作为记忆表示的作用。我们在 5 月收购了这家公司，这批资料包含约 35 万个文件、大约 420M token。我们围绕这些资料创建了一个含 25 个问题的评估集，并给 Claude 配备搜索工具。我们还让 Claude 通过 dreaming，基于这些文件构建 wiki。在 128 个会话中，我们提示 Opus 5 智能体探索文件、编写或修正相互链接的 wiki 页面、合并重复内容，并对照来源核查陈述。

每个会话都接着前面会话中智能体的进展继续工作，并用共享日志协调。当 dreaming 从两个会话扩展到 128 个会话时，这 25 个问题中满足的评分标准比例，从 13% 提升到了 48%，见图 10。

Claude 会逐步构建 wiki。创建初始 wiki 后，它会通过后续 dreaming 轮次增加、编辑或修剪内容。在 dreaming 的早期阶段，Claude 的知识像刚入职的新员工，仅靠 wiki 回答问题的能力有限。Dreaming 越多，它的知识地图就越丰富，逐渐接近熟悉业务的老员工。在测试中，我们发现，同时提供搜索工具时，wiki 对 Claude 的帮助最大。两者一起使用时，随着 wiki 扩大，Claude 的综合得分从 54% 升到 61%；如果只用搜索工具，得分为 53%。仅靠 wiki 回答问题时，Claude 的最好得分为 48%。结合搜索与 wiki，还让每个问题的 token 消耗减少了约 2 万。

![图十：中间是在公司文档语料上提出的 25 个问题的得分，展示了 Claude 在连续会话中构建 wiki 时的变化。左右两侧分别是经过两个和 128 个会话后的 wiki 示例，每个点代表一个页面，连线表示页面间的链接。](https://wechat2rss.bestblogs.dev/img-proxy/?k=13d09322&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvk7TUzpbyf9nSicMUaT6BNibAYTA5fTC11HQnbVdLQ5oTvH33Azib8vZSZBtTXtHBZofibU03rvzH3O288baxh7tMtsHoRZgHM99yw%2F640%3Ffrom%3Dappmsg)

图十：中间是在公司文档语料上提出的 25 个问题的得分，展示了 Claude 在连续会话中构建 wiki 时的变化。左右两侧分别是经过两个和 128 个会话后的 wiki 示例，每个点代表一个页面，连线表示页面间的链接。

我们想测试哪些任务能从 wiki 中受益。为此，我们使用了 Harvey LAB 基准，以及一批并购相关文档。这个基准给 Claude 提供一组文档，让它根据内容生成法律简报，再按一组标准给简报评分。这些评估或许没有玩《宝可梦》那么有趣，但能为构建 wiki 提供多样化的文档集合。

我们让 Claude 用这些文档构建 wiki，随后分别通过查阅 wiki 和直接搜索文件，让它回答并购问题或生成 LAB 基准要求的法律简报。一项测试提出了 24 个并购相关问题，见图 11 左。其中超过一半需要 Claude 跨多份文档查找信息，许多还需要判断或计算。在这些项目上，也就是图中的红色和橙色连线所对应的项目，Claude 查阅 wiki 时得分为 87%，只用搜索时则为 73%。

![图十一：每个面板的左侧列出评分项目，右侧列出满足这些要求所需的来源文档。左图是 24 个并购问题，主要可以通过公开申报文件回答，其中超过一半的评分标准需要整合多份文档的信息。右图是 wiki 没有带来明确收益的一项 LAB 任务，大部分评分标准只需查阅单份文档就能满足。](https://wechat2rss.bestblogs.dev/img-proxy/?k=36390709&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvn6eO45nFzzkYEB2Y5oOblgyfez2DLWTQOj8dpKm5Ty2Dica7d8bE0CkezxS8nZb1gc5lU5ztia6G2x6HicxTyH5G7Jib4WqDqrX0E%2F640%3Ffrom%3Dappmsg)

图十一：每个面板的左侧列出评分项目，右侧列出满足这些要求所需的来源文档。左图是 24 个并购问题，主要可以通过公开申报文件回答，其中超过一半的评分标准需要整合多份文档的信息。右图是 wiki 没有带来明确收益的一项 LAB 任务，大部分评分标准只需查阅单份文档就能满足。

另一些情况下，wiki 的用处要小得多。在一项 LAB 任务中，见图 11 右，法律简报的评分要求往往可以通过对单份文档做文本搜索来满足，与搜索相比，wiki 没有带来明显性能提升。在另一项 LAB 任务中，wiki 甚至比原始文档还大，见图 12。这就像博尔赫斯的一段式短篇《论科学的严谨》中，那些画出了一张与帝国本身一样大的精细地图的制图师：Claude 创建了一个极其详尽的 wiki，实际上却没有做任何抽象。

![图十二：Wiki 膨胀到了比原始文件更大的规模。](https://wechat2rss.bestblogs.dev/img-proxy/?k=15852dc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvniaLicBGYAy7mjgWP8PzPxqmvbe1lh8mthUA5eyYdVWRic1OX6oLGuYcbnVyutMDRmQ9v0GhQGat9ic2ib5utpZibE4UWrBLoxaMibgE%2F640%3Ffrom%3Dappmsg)

图十二：Wiki 膨胀到了比原始文件更大的规模。

### Dreaming 可以把笔记提升到记忆层级的上层

Dreaming 还可以把笔记提升到记忆层级的顶部，让智能体的 harness 在每次会话开始时，预先将它们载入 Claude 的上下文，见图 13。这样，Claude 就不必主动搜索这些内容，甚至不必事先知道有内容值得搜索。

把记忆带入新会话，也就是一种上下文注入，必须谨慎进行。注入的记忆会占用宝贵的 token，而一条错误笔记可能被带入每一次会话。载入笔记也不意味着 Claude 一定会照着做：我们的 Claude Code 文档提醒，越长的指令文件，越会降低遵循程度。因此，记忆层级的最上层必须保持相对精简。Dreaming 在这里的大量工作，就是让它保持精简：把部分细节向下移动，只留下链接。

Claude Code 的自动记忆也以类似方式保持注入层精简，只是由 Claude 在会话期间维护。Claude 不会在每次会话中把全部自动记忆都载入上下文窗口，而只载入 `MEMORY.md` 的前 200 行或 25KB。这部分开头内容充当索引，告诉 Claude 它知道些什么，以及应该去哪里找。

![图十三：Dreaming 可以向记忆层级的顶部写入内容。注入的上下文会在每次会话中载入；下面各层则在 Claude 需要时再读取或搜索。](https://wechat2rss.bestblogs.dev/img-proxy/?k=7335495b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvlnBD5LQ8qQVfXU0Au7sEC59fAcwwaJnjHibQddWKtyEnroIucE7P74aadrCibqrSIL1DgDklic6LnHNFHrvl1aZTcf2ON2BOjBJw%2F640%3Ffrom%3Dappmsg)

图十三：Dreaming 可以向记忆层级的顶部写入内容。注入的上下文会在每次会话中载入；下面各层则在 Claude 需要时再读取或搜索。

### Dreaming 可以围绕特定目标组织记忆

Dreaming 还可以塑造记忆的增长方式。例如，像 Claude Duet 这样的助手，往往会受益于围绕所服务对象组织的记忆。Dreaming 也可以经过调整，让记忆服务于特定目标。

指导记忆增长的要求因任务而异，需要告诉 Claude 哪些信息真正重要。例如，LAB 基准中的一项任务模拟公司收购，并提供了一组合同。法律简报的评分依据，是它能否准确描述合同条款。

起初，我们只给了生成 wiki 的基本要求，没有告诉 Claude 应该怎样使用 wiki。这项任务高度依赖合同条款。在构建 wiki 时，多个智能体同时向一张共享的合同条款表写入内容，见图 14 左。

![图十四：调整指令前后，有多少项纳入评分的合同事实被保留在 wiki 中。左侧是多个智能体写同一个共享页面，57 项事实中保留了 41 项；右侧是每份合同由一个智能体负责，分别写入独立页面并逐字引用条款，57 项事实全部保留。](https://wechat2rss.bestblogs.dev/img-proxy/?k=82800a1a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmy3HcwnBGe3KsLlu39ZRHOoic9sY3WGtiaT1qUENJnc44Sw5PDyjfL4gYR7TNsbfFaWG7qNEkgQDZnchWxibAfNaqjmVgrEDpzY0%2F640%3Ffrom%3Dappmsg)

图十四：调整指令前后，有多少项纳入评分的合同事实被保留在 wiki 中。左侧是多个智能体写同一个共享页面，57 项事实中保留了 41 项；右侧是每份合同由一个智能体负责，分别写入独立页面并逐字引用条款，57 项事实全部保留。

结果是，这个 wiki 缺少关键事实。我们给基于它生成的法律简报评分时发现，Claude 只包含了 57 项事实中的 41 项，即 72%。检查问题后，我们发现，共享表格对合同条款的概括不够准确，而且因为智能体互相覆盖工作成果，一些条款被完全遗漏。

合同条款是 wiki 中最重要的部分，但原来的指令没有说明这一点。为了找到更好的指令，我们运行了一个循环：让 Claude 反思失败，提出指令修改，再重新构建 wiki。通过这个循环，Claude 发现忠实保留合同条款有多重要，并据此重写了构建 wiki 的指令。

每份合同在 wiki 中都有了自己的页面，由一个智能体编写，逐字引用条款，而不再把它们概括进共享表格。我们再给基于改进后 wiki 生成的法律简报评分时，能够满足的评分标准从 72% 提升到了 100%。

### Dreaming 可以补齐单次会话留下的缺口

Claude 写记忆笔记时，只能看到那一次会话中的上下文。Dreaming 则可以跨多个会话搜索，寻找共同模式，或者纠正反复出现的错误。

为 LAB 基准构建 wiki 时，例如图 14 中的案例，Claude 有时会链接到尚未创建的页面。第二轮 dreaming 补上了不少这类缺口。在一项任务中，见图 15，dreaming 找到了九条指向缺失页面的链接，并将它们重新指向对应同一份文档的现有页面。它还增加了三个新页面，其中包括索引，以完善 wiki。

![图十五：第二轮 dreaming 前后的 wiki。](https://wechat2rss.bestblogs.dev/img-proxy/?k=f90f554a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkRMb8alaRUYUUOL9Ym9XK9ShDia9Yia1yoicCp85o2fbCkEgeU1OexIiaZAuBbrIZRlia4t67ibIAs1PKUxKeU62m223lsl3csCib8B4%2F640%3Ffrom%3Dappmsg)

图十五：第二轮 dreaming 前后的 wiki。

### 回望过去 面向未来

如何为智能体设计记忆系统，仍有许多开放问题。其中之一是 Claude 应该在什么时候创建记忆。Claude 处理任务时，可以向文件夹、文件或数据库这样的记忆存储写入内容，从事件发生的源头捕捉重要信息，让关键细节立即可供后续对话轮次或会话使用。但当场记笔记，难免会分散它对主要任务的注意力。相比之下，dreaming 可以把记忆创建移到后台，只是其产出未必能立即供 Claude 使用。

另一个问题是，如何让记忆可靠地保持最新。Claude 可能作出错误预测，也可能写下从一开始就不对的规则。记忆还可能随环境变化而偏离实际，失去相关性。Dreaming 是纠正这类错误的一种方式，见图 8，但需要计算资源。让 Claude 持续检查自己的全部记忆，可能并不现实。更重要的做法，可能是把 dreaming 集中在容易变化的信息上，或者仔细调整 dreaming 的频率，例如根据记忆被访问的频率来安排。

把会话记录搜索作为 Claude 记忆的基础，也是一种合理选择。有时，把 wiki 等表示形式与搜索结合起来会很有效，见图 10。但 Claude 仍需要投入计算资源维护这些记忆表示，确保错误和幻觉不会越积越多。

尽管 Claude 对什么重要的判断已经进步，没有哪个模型能真正知道未来的对话轮次会发生什么。Dreaming 给了 Claude 一个回望过去的机会：投入计算资源来组织记忆、纠正错误，并维护能让未来会话更容易获取记忆的表示形式。随着 Claude 能力增强，记忆系统也会继续演进。如何设计 Claude 的记忆系统，我们还有很多需要学习。

可以参阅我们的 cookbook，开始尝试 dreaming 和知识 wiki。

## 作者与致谢

### 致谢

本文由 Lance Martin 撰写，Caitlin Love、Tom Chivers、Rebecca Hiscott、Jake Eaton 和 Blake Wilson 提供编辑指导。感谢 Barry Zhang、Theodora Chu、Daliang Li、Mahesh Murag、Jake Noble、Ravi Trivedi、Tina Vachovsky、Brad Abrams、Henry de Valence、Jeremy Fox、Matt Bell、Allen Li、Chris Gorgolewski、Eugene Yan、Artur Renault、Wei Zhang 和 Kevin Chen 的讨论与贡献，也感谢 David Hershey 为 Claude Plays Pokémon 提供的帮助。图表由 Monika Tuchowska 制作。

## 参考链接

* 原文：<https://www.anthropic.com/research/components-of-agent-memory>
* 海马体与互补学习系统：<https://stanford.edu/~jlmcc/papers/McCMcNaughtonOReilly95.pdf>
* 部分经历如何成为长期记忆：<https://www.science.org/doi/10.1126/science.adk8261?referrer=https%3A%2F%2Fwww.google.com%2F>
* 静息中的记忆重放：<https://www.nature.com/articles/s41467-018-06213-1>
* 经历与长期知识的整合：<https://www.nature.com/articles/s41593-019-0467-3>
* Sleep-time Compute：<https://arxiv.org/abs/2504.13171>
* Managed Agents Dreams：<https://platform.claude.com/docs/en/managed-agents/dreams>
* Google SLEEP 框架：<https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/>
* 上下文学习与归纳头：<https://www.anthropic.com/research/in-context-learning-and-induction-heads>
* 上下文压缩：<https://platform.claude.com/docs/en/build-with-claude/compaction>
* 重要记忆的标记：<https://www.nature.com/articles/385533a0>
* Claude Memory Tool：<https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool>
* CL-Bench 1.0：<https://continual-learning-bench.com/news/cl-bench-1-0/>
* Claude Managed Agents：<https://platform.claude.com/docs/en/managed-agents/overview>
* Managed Agents 记忆目录：<https://platform.claude.com/docs/en/managed-agents/memory>
* Claude Plays Pokémon：<https://www.youtube.com/watch?v=CXhYDOvgpuU>
* Karpathy 的 LLM Wiki：<https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>
* Harvey LAB：<https://github.com/harveyai/harvey-labs>
* Claude Code 记忆文档：<https://code.claude.com/docs/en/memory>
* Claude Duet：<https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>
* Dreaming cookbook：<https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow>
* 知识 Wiki 快速入门：<https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9d7be62c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650456664%26idx%3D1%26sn%3D71bfd3f5ea3f7a2c8e43be8b47b02500)
