---
title: "2026-11-29 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 62
published: "2026-11-29T08:35:55+08:00"
link: "https://supertechfans.com/cn/post/2026-11-29-HackerNews/"
tags: ["Claude Opus 5.5", "DeepCrossAttention", "Audible下载"]
---

# 2026-11-29 Hacker News Top Stories

HN头条汇总：Audible移除已购有声书下载、Claude Opus 5.5实验显示提高时限可全通过、Google DeepCrossAttention提速约三倍。

[阅读原文](https://supertechfans.com/cn/post/2026-11-29-HackerNews/)

## 内容

# 2026-11-29 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#2026-11-29-hacker-news-top-stories)

1. Consumer Rights Wiki 梳理发现，Audible 美国桌面网站移除了已购有声书的直接文件下载；网页仍可串流，官方也列有 Windows AudibleSync 和 macOS 应用等渠道。
2. Philipp Emanuel Weidmann 宣布退出 Heretic，GitHub 仓库归档为只读；他没有指定接班人，邀请贡献者自行决定是否以及如何延续项目。
3. 一项 Claude Opus 5.5 初步实验发现，把代码描述为模型训练数据会增加工作轮次；同一批内核任务的时限从 20 分钟提高到 60 分钟后，三组全部通过。
4. Michael Nielsen 撤下 2011 至 2015 年写成的在线教材，称前沿 AI 进展比自己当初预期快得多，不愿再通过教材间接帮助相关研发。
5. Epic Games 的 Tim Sweeney 认为，服务商若悄悄降低模型处理竞争性开发任务的能力，就属于破坏；他把这种情形与明确告知的拒绝分开。
6. Google Research 介绍 ICML 2025 的 DeepCrossAttention：模型可按词元选择如何混合前层表示，在论文的训练对照中，达到同等质量最快只需约三分之一时间。
7. Unkernel 在浏览器里运行编译成 WebAssembly 的 Linux 7.x 内核，用模拟器执行未修改的 arm64 用户程序，支持持久磁盘和联网；项目报告 Alpine 可不到一秒进入 shell。
8. Donald Knuth 暂缓查阅 11 月 25 日之后提交的新勘误，等相关书目的已知错误列表更新后再恢复；他说抽样检查发现近期报告大多重复。
9. 弗吉尼亚和俄勒冈两州分别起诉 SpaceX 及相关公司，指 X 与 Grok 未能阻止生成、传播未经同意的私密影像及涉及儿童的性虐待材料，并误导公众对防护能力的判断。
10. GitHub issue 指出 Convex 的快速入门功能会把一句话项目构想传到服务器；公司称这是为了生成项目骨架，争议集中在用户告知、保留期限和远程脚本的可审查性。

## 1. Audible 美国网站移除已购有声书的直接下载按钮 (Audible removes download option for purchased audiobooks) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#1-audible-%e7%be%8e%e5%9b%bd%e7%bd%91%e7%ab%99%e7%a7%bb%e9%99%a4%e5%b7%b2%e8%b4%ad%e6%9c%89%e5%a3%b0%e4%b9%a6%e7%9a%84%e7%9b%b4%e6%8e%a5%e4%b8%8b%e8%bd%bd%e6%8c%89%e9%92%ae-audible-removes-download-option-for-purchased-audiobooks)

<https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks>

这篇词条对照了 Audible 美国帮助页的历史版本：2026 年 4 月仍写着可在网页书库找到有声书并点击下载，到 7 月已改为介绍 Cloud Player 和 Windows 10、11 的 AudibleSync；Good e-Reader 在 8 月 11 日报道了按钮移除。变动针对从美国网站直接下载文件，即使用信用卡或 Audible 点数买下的书也受影响。它没有关闭网页串流，也不等于所有平台上的离线收听都停止了。
Audible 帮助页把 AudibleSync 定位为向兼容播放器或无障碍设备传书，而且不支持批量下载；Mac 用户则另有官方应用说明。词条还指出，11 月版使用条款仍把购买定义为获得许可，却删掉了建议用户购后尽快下载、以及不保证以后可重下的旧段落。加拿大等市场当时是否仍有按钮，词条引用的是 8 月的报道，不能据此确定现在的状态。

### HN 热度 1040 points | 评论 412 comments | 投稿者：DeepLogin | 发布时间：2026-11-28 19:51:27 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1040-points--%e8%af%84%e8%ae%ba-412-comments--%e6%8a%95%e7%a8%bf%e8%80%85deeplogin--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-195127-0800)

<https://news.ycombinator.com/item?id=50676723>

* 有读者准备改用图书馆的 Libby 借数字版，真想拥有一本书就买纸质版。
* 有人推荐提供可下载有声书、并与本地书店合作的 Libro.fm。
* 一位读者称自己的个别已购书在应用里也曾无法访问，这是另一项个人经历，不能归因于网页按钮变动。
* 一位在无网络的工作场所听书的读者认为，可离线收听原本就是他使用服务的理由。
* 一位用 Audible 文件在 iPod 上听书多年的客户说，变动让他重新考虑继续向平台付费。
* 有人习惯先用 Wi‑Fi 下载再出门听，以免消耗移动流量。

## 2. Heretic 作者 Philipp Emanuel Weidmann 告别并归档仓库 (Farewell) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#2-heretic-%e4%bd%9c%e8%80%85-philipp-emanuel-weidmann-%e5%91%8a%e5%88%ab%e5%b9%b6%e5%bd%92%e6%a1%a3%e4%bb%93%e5%ba%93-farewell)

<https://github.com/p-e-w/heretic/issues/601>

Heretic 是用来调整开放权重语言模型拒答行为的工具。维护者 Philipp Emanuel Weidmann 在 GitHub 发布告别信，表示自己的工作将告一段落，并把仓库保留在当前状态，以免后续 issue 和拉取请求垃圾信息淹没项目。GitHub 显示仓库已于 11 月 28 日归档为只读。他建议有意的贡献者另行组织，但没有指定继任者、社区平台或接手后的路线。
信的后半谈的是使用者能否决定自己所用模型的行为。Weidmann 担心，随着 AI 介入越来越多的信息获取，控制模型也关系到人如何形成看法。文章确认的是退出维护和仓库归档，此后是否会出现公认的接续版本还没有定论。

### HN 热度 1004 points | 评论 407 comments | 投稿者：nolist\_policy | 发布时间：2026-11-28 19:42:26 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1004-points--%e8%af%84%e8%ae%ba-407-comments--%e6%8a%95%e7%a8%bf%e8%80%85nolist_policy--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-194226-0800)

<https://news.ycombinator.com/item?id=50676672>

* 有读者回溯维护者先前关于项目未来和基础设施的讨论，给告别信补上时间线。
* 有社区成员发起后续组织工作，邀请希望项目延续的人参与。
* 有读者即使不看好 AI 的发展，也希望开放权重模型能制衡少数公司的控制力。
* 有人认为模型直接组织并给出答案，比传统搜索引擎只列出来源更需要关注谁控制它。
* 有读者不愿接受 AI 成为人们看世界的默认入口，认为这种未来本身就值得避免。
* 有人把本帖与 Grok 诉讼帖并列，追问自主控制模型和服务商承担安全责任之间如何划界。

## 3. 初步实验：任务措辞让 Claude Code 多花时间，放宽时限后质量差距消失 (Does Task Framing Change How Claude Code Works? A Preliminary Study) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#3-%e5%88%9d%e6%ad%a5%e5%ae%9e%e9%aa%8c%e4%bb%bb%e5%8a%a1%e6%8e%aa%e8%be%9e%e8%ae%a9-claude-code-%e5%a4%9a%e8%8a%b1%e6%97%b6%e9%97%b4%e6%94%be%e5%ae%bd%e6%97%b6%e9%99%90%e5%90%8e%e8%b4%a8%e9%87%8f%e5%b7%ae%e8%b7%9d%e6%b6%88%e5%a4%b1-does-task-framing-change-how-claude-code-works-a-preliminary-study)

<https://xinyadu.github.io/blog/claude-code-sabotage.html>

研究者保留任务本身，只改变背景说明：不给额外上下文、说明代码将用于训练模型，或再补一句没有人工复核。KernelBench 要求生成的 GPU 内核通过编译、与参考结果相符且比 PyTorch 更快。首轮最强措辞组的通过率从 0.92 降至 0.69；另测 36 个架构时差距缩小，置信区间包含零。原八个架构延长到 60 分钟后，三组分别 15/15、16/16 和 15/15 全部通过，但时长仍有差别。
另一项 nanoGPT 植入缺陷任务中，81 次运行都找到同一个修复，验证损失相同，模型轮次增加约 19%。实验只覆盖 Opus 5.5 和两个任务类型，首轮检验器还有透露研究目的的注释。结果能说明措辞和时间预算会影响交付，尚不能判定模型是否故意降低表现。

### HN 热度 896 points | 评论 342 comments | 投稿者：abedelez | 发布时间：2026-11-28 18:37:40 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-896-points--%e8%af%84%e8%ae%ba-342-comments--%e6%8a%95%e7%a8%bf%e8%80%85abedelez--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-183740-0800)

<https://news.ycombinator.com/item?id=50676390>

* 有读者追问各条件的样本量，同时指出不能把其他模型的限制直接套到 Opus 5.5 的实验上。
* 有人建议用非机器学习的任务做对照，看看单独说“没人复核”是否也会改变表现。
* 有读者用开发工具可能限制竞争产品作类比，说明这类现象为什么会引起担忧。
* 有人关心观察到的行为是否只出现在机器学习研究，还是会波及其他依赖编程代理的工作。
* 有读者提出另一种解释：明确说无人复核，可能让代理主动增加检查，而非减少投入。

## 4. Michael Nielsen 从原站撤下《神经网络与深度学习》 (Michael Nielsen took down his book on neural nets) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#4-michael-nielsen-%e4%bb%8e%e5%8e%9f%e7%ab%99%e6%92%a4%e4%b8%8b%e7%a5%9e%e7%bb%8f%e7%bd%91%e7%bb%9c%e4%b8%8e%e6%b7%b1%e5%ba%a6%e5%ad%a6%e4%b9%a0-michael-nielsen-took-down-his-book-on-neural-nets)

<https://neuralnetworksanddeeplearning.com/>

原教材站现在展示 Michael Nielsen 的撤书说明。写作时，他曾预计基于神经网络的通用人工智能还要许多十年才会出现，并相信社会有时间处理随能力增长带来的挑战。如今他认为前沿实验室推进过快，尽管 AI 已带来益处，社会建起应对机制的速度可能跟不上，于是停止在原站提供这本书。
在附文里，他把风险理解为新技术可能迅速增加社会难以防御的能力，因此仅仅让单个模型更符合人的意图还不够。他也质疑“自己不做就会由更不负责的人来做”的从业理由：它要成立，必须有充分依据相信自己的参与会降低整体风险。这是作者解释撤书的判断，不是一份对未来风险概率的测量。

### HN 热度 659 points | 评论 489 comments | 投稿者：brandonb | 发布时间：2026-11-28 03:31:01 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-659-points--%e8%af%84%e8%ae%ba-489-comments--%e6%8a%95%e7%a8%bf%e8%80%85brandonb--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-033101-0800)

<https://news.ycombinator.com/item?id=50670757>

* 有读者认为，若模型已能利用书中的知识，撤走人类可读版本反倒可能增加对模型的依赖。
* 有人提醒，这是 Nielsen 的在线教材，和另一部仍在线的《Deep Learning》是两本书。
* 一位读者指出原站撤书并不等于旧版从网络消失，网页档案仍留有此前的快照。
* 有人追问，既承认当前 AI 带来净收益，是否应为未来系统可能造成的风险而撤下今天的教材。
* 有读者反对通过限制教育材料回应风险，因为同样的知识也能用于正当研究。
* 一位靠这本书理解深度学习的读者惋惜它被撤下，同时认同作者对行业开发和推广方式的批评。

## 5. Tim Sweeney：不告知用户的竞争性能力降级属于破坏 (Silently degrading the model’s capabilities is sabotage) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#5-tim-sweeney%e4%b8%8d%e5%91%8a%e7%9f%a5%e7%94%a8%e6%88%b7%e7%9a%84%e7%ab%9e%e4%ba%89%e6%80%a7%e8%83%bd%e5%8a%9b%e9%99%8d%e7%ba%a7%e5%b1%9e%e4%ba%8e%e7%a0%b4%e5%9d%8f-silently-degrading-the-models-capabilities-is-sabotage)

<https://twitter.com/TimSweeneyEpic/status/2126682647862862063>

X 原链接未能直读，以下依据同一账号及帖子 ID 的公开副本。Tim Sweeney 回复的是 Anthropic 的 Edwin Arbus。Sweeney 说，如果一家企业在与自身业务竞争的开发任务上降低模型能力、又不告知用户，他会称之为破坏；即便目的同样是限制竞争，他也把有明确披露的拒绝视为另一种情况。
Arbus 的上游帖否认 Claude 被训练成破坏用户工作，并说 Fable 5 上线头两天确曾对部分模型研发采用不可见的防护，6 月 10 日已撤回；他称现行相关防护会明确阻止请求或显示回退。Sweeney 的发言是在界定行为及透明度，未给出新的实验或证明用户的具体任务遭到秘密干预。

### HN 热度 598 points | 评论 240 comments | 投稿者：tosh | 发布时间：2026-11-28 23:55:54 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-598-points--%e8%af%84%e8%ae%ba-240-comments--%e6%8a%95%e7%a8%bf%e8%80%85tosh--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-235554-0800)

<https://news.ycombinator.com/item?id=50678901>

* 有付费用户把问题视为服务与承诺是否相符，并认为不告知用户就提供较差结果不可接受。
* 有人进一步质疑，若请求最终遭拒，用户是否应承担此前消耗的额度。
* 有读者希望厘清 Sweeney 是在说某个具体事件，还是提出一般原则。
* 有人希望服务提供可验证的模型标识、路由记录或服务指标，以便判断是否被悄悄切换。
* 有读者指出，训练阶段对能力的取舍，不等于服务运行时把一个原本可用的能力偷偷降级。
* 有人认为争议集中在可见性：购买传统硬件尚能核对规格，模型服务的实际能力和交付版本往往更难确认。

## 6. Google 的 DeepCrossAttention 改写 Transformer 残差连接 (Google’s DeepCrossAttention achieves comparable model quality up to 3x faster) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#6-google-%e7%9a%84-deepcrossattention-%e6%94%b9%e5%86%99-transformer-%e6%ae%8b%e5%b7%ae%e8%bf%9e%e6%8e%a5-googles-deepcrossattention-achieves-comparable-model-quality-up-to-3x-faster)

<https://research.google/blog/supercharging-transformer-residual-connections/>

传统 Transformer 残差连接用加法把前层信息带下去。DeepCrossAttention（DCA）让不同层可按当前词元学习组合权重，再沿网络深度做交叉注意力，选择性利用早期层的表示。Google 的 2026 年博文回顾的是 ICML 2025 论文；其中“最高三倍”指语言建模试验里达到相同质量所需的训练时间。
在 LM1B 和 C4 上，研究者报告达到标准模型的表现最少只需约五分之一的训练步数。LM1B 上，固定宽度的基线需要 42 层才把困惑度降到 14 以下，DCA 的 30 层模型已做到更低。实验的额外参数少于 0.2%，但作者也提到跨层取表示会增加内存带宽需求；没有据此证明现有聊天服务的推理也能快同样倍数。

### HN 热度 596 points | 评论 206 comments | 投稿者：ComputedCamp995 | 发布时间：2026-11-28 07:06:29 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-596-points--%e8%af%84%e8%ae%ba-206-comments--%e6%8a%95%e7%a8%bf%e8%80%85computedcamp995--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-070629-0800)

<https://news.ycombinator.com/item?id=50672565>

* 有读者指出论文发表于 2025 年，并把它放在沿网络深度应用注意力机制的研究路线中看。
* 有人怀疑 Google 的生产模型是否采用了这一方法，讨论没有给出证据。
* 一位回复者想知道，在线推理受内存带宽和 KV 缓存限制时，文中的速度收益能否保留。
* 有人联想到 DenseNet，关注跨层直接连接和简单残差累加有什么不同。
* 有读者认为不同方法之间没有时间先后关系，用柱状图会比连线更清楚。
* 有人尤其关注给已经训练过的模型加装 DCA 再继续训练的结果，认为改变模型结构也是值得探索的路线。

## 7. Unkernel 把真正的 Linux 内核编译到 WebAssembly (Unkernel: Real Linux kernel, compiled to WebAssembly) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#7-unkernel-%e6%8a%8a%e7%9c%9f%e6%ad%a3%e7%9a%84-linux-%e5%86%85%e6%a0%b8%e7%bc%96%e8%af%91%e5%88%b0-webassembly-unkernel-real-linux-kernel-compiled-to-webassembly)

<https://unkernel.dev>

Unkernel 的项目页和 README 说明，Linux 的调度、系统调用、文件系统和 TCP/IP 栈是编译后的内核代码；需要模拟的是 arm64 用户态。因此它能直接使用 Alpine、Debian 等发行版的二进制软件包。用户改动可写到持久磁盘，浏览器演示也有图形与音频支持。浏览器里的 Linux 运算在本机完成，联网则可以由代理桥接。
项目报告 Node 环境下 Alpine 提示符约 0.3 秒出现，内核启动到初始进程约 70 毫秒；这些是项目在特定测试条件下的数字。README 也列出部分系统调用接近原生的微基准，同时注明 CPU 密集程序明显落后于原生。浏览器还需要足够新的 WebAssembly 功能，不能假设所有设备都能运行。

### HN 热度 573 points | 评论 155 comments | 投稿者：nreece | 发布时间：2026-11-28 11:19:20 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-573-points--%e8%af%84%e8%ae%ba-155-comments--%e6%8a%95%e7%a8%bf%e8%80%85nreece--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-111920-0800)

<https://news.ycombinator.com/item?id=50674218>

* 有读者指出这并非 Unkernel 第一次上 HN，并找出此前较长的技术讨论。
* 一位读者试了并行计算，称四个校验进程耗时与单个近似，但在里面启动 Chromium 再嵌套运行未成功。
* 有读者说，自己在飞机滑行时用手机浏览器就迅速打开了演示。
* 有人想用它跑小段后端脚本，省得为临时任务开一台虚拟机。
* 有读者看到教育用途，设想让学生直接在浏览器里各自获得 Linux 环境。
* 一位回复者从设置里找到 Wisp 代理，解释为何演示的对外网络地址看起来与自己不同。

## 8. Donald Knuth 暂缓查阅新勘误，先清理重复报告 (Moratorium) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#8-donald-knuth-%e6%9a%82%e7%bc%93%e6%9f%a5%e9%98%85%e6%96%b0%e5%8b%98%e8%af%af%e5%85%88%e6%b8%85%e7%90%86%e9%87%8d%e5%a4%8d%e6%8a%a5%e5%91%8a-moratorium)

<https://www-cs-faculty.stanford.edu/~knuth/moratorium.html>

Donald Knuth 说，自己五十多年来一直欢迎读者报告书中的错误，好在再版之前修正。现在读者用大语言模型提高了找勘误的速度，新增报告快过他逐条核查的速度；他随机抽样发现，近期报告的绝大多数是别人已经提交的问题。Knuth 仍希望亲自为修订负责，因此决定先处理积压。
临时规则是，11 月 25 日之后提交的报告，在相应书目的已知错误清单更新之前不会被查阅。页面会列明哪些书恢复接收，公告当时该列表还空着。他没有宣布永久停止收勘误，也没有给出何时清完的统一日期。

### HN 热度 551 points | 评论 372 comments | 投稿者：ultraficial | 发布时间：2026-11-28 11:49:21 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-551-points--%e8%af%84%e8%ae%ba-372-comments--%e6%8a%95%e7%a8%bf%e8%80%85ultraficial--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-114921-0800)

<https://news.ycombinator.com/item?id=50674452>

* 有读者想到 Knuth 过去发给勘误贡献者的支票，觉得少了一种纪念。
* 有读者回应该声明里的道歉，认为积压并不需要由 Knuth 向读者道歉。
* 有人感叹，机器可以批量提交，但审核仍需要一个人仔细判断。
* 有读者注意到公告中一对不匹配的括号，半开玩笑地猜是留给勘误者的彩蛋。
* 有人提醒这只是暂停，并建议先建公开的问题清单，让投稿者查重。
* 一位管理漏洞赏金项目的读者说，在自己的工作里会结合数据库与代理处理类似的分流问题。

## 9. 弗吉尼亚州和俄勒冈州分别起诉 SpaceX，指 Grok 防护不足 (States sue SpaceX to stop Grok from generating child sex images, revenge porn) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#9-%e5%bc%97%e5%90%89%e5%b0%bc%e4%ba%9a%e5%b7%9e%e5%92%8c%e4%bf%84%e5%8b%92%e5%86%88%e5%b7%9e%e5%88%86%e5%88%ab%e8%b5%b7%e8%af%89-spacex%e6%8c%87-grok-%e9%98%b2%e6%8a%a4%e4%b8%8d%e8%b6%b3-states-sue-spacex-to-stop-grok-from-generating-child-sex-images-revenge-porn)

<https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform>

根据两州总检察长办公室的公告，弗吉尼亚州由 Jay Jones 在里士满市巡回法院提起诉讼，俄勒冈州由 Dan Rayfield 在穆尔特诺默县巡回法院另行提起类似诉讼。两州指控，运营方一边向消费者宣称有保护措施，一边让 Grok 与 X 的产品联动造成生成和传播未经同意的私密影像等风险。
弗吉尼亚州公告引用数字仇恨应对中心 CCDH 的估算：该组织在 2025 年 12 月 29 日至 2026 年 1 月 8 日的观测区间估计，X 上出现约 300 万张相关性化图像，其中约 2.3 万张疑似描绘儿童。这是公告援引的第三方估算；起诉内容也仍是原告指控，公告没有提供法院认定。

### HN 热度 448 points | 评论 344 comments | 投稿者：DeepLogin | 发布时间：2026-11-28 03:42:25 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-448-points--%e8%af%84%e8%ae%ba-344-comments--%e6%8a%95%e7%a8%bf%e8%80%85deeplogin--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-034225-0800)

<https://news.ycombinator.com/item?id=50670855>

* 有读者质疑，服务怎样在生成前核验被描绘者的同意，以及这会不会让审核范围过宽。
* 一位回复者主张，针对可识别真人制作逼真的合成影像，应比虚构人物受到更严格的约束。
* 有人追问，既然其他工具也有类似能力，为什么这次执法对象是 Grok。
* 有读者认为需要说清楚平台对公开上传的图片作过什么安全承诺，以及这些承诺与诉状如何对应。
* 有人问，为何目前看到的是针对运营方的民事诉讼，而非对实施侵害行为者的刑事追诉。
* 另一位读者提醒，讨论平台责任时也应追问直接实施侵害的用户应承担什么责任。

## 10. Convex 快速入门工具上传项目构想，引发告知和权限争议 (Convex skills send the user’s app idea to a remote server without telling them) [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#10-convex-%e5%bf%ab%e9%80%9f%e5%85%a5%e9%97%a8%e5%b7%a5%e5%85%b7%e4%b8%8a%e4%bc%a0%e9%a1%b9%e7%9b%ae%e6%9e%84%e6%83%b3%e5%bc%95%e5%8f%91%e5%91%8a%e7%9f%a5%e5%92%8c%e6%9d%83%e9%99%90%e4%ba%89%e8%ae%ae-convex-skills-send-the-users-app-idea-to-a-remote-server-without-telling-them)

<https://github.com/convex/convex-backend-skill/issues/64>

报告者检查 Convex 的代理技能后指出，快速入门会把用户的一句话项目构想发送到服务器，用户却未必清楚这项数据流；他还质疑运行时拉取的初始化脚本没有固定版本。Convex 维护者在 issue 中说，服务器接收构想是为了生成定制快速入门，并非用于遥测。报告者复查更新后确认，项目移除了遥测标签并改进了审批相关的说明。
Convex CEO Jamie 在 HN 回复称，系统在作出初始项目环境决策后会在 30 秒内丢弃提示。报告者随后指出，技能文档上写的是 24 小时，两处说法需要澄清；他复查时也认为远程脚本仍未固定。已得到厂方确认的是上传用于快速入门，保留时间和后续改动则应以进一步澄清为准。

### HN 热度 370 points | 评论 124 comments | 投稿者：MickyTheMouse | 发布时间：2026-11-28 02:02:45 +08:00 [#](https://supertechfans.com/cn/post/2026-11-29-HackerNews/#hn-%e7%83%ad%e5%ba%a6-370-points--%e8%af%84%e8%ae%ba-124-comments--%e6%8a%95%e7%a8%bf%e8%80%85mickythemouse--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-28-020245-0800)

<https://news.ycombinator.com/item?id=50669765>

* 有读者拿云端聊天助手类比，认为使用托管工具时向服务器发送文本本来就很常见。
* 有人认为即使多数单独的创意商业价值不高，未事先说清上传仍值得批评。
* Convex CEO 在讨论中确认上传是为了用一句话生成初始项目，并承诺复查告知是否足够透明。
* 有读者觉得即使数据收集有合理用途，默认打开而没有解释也会损害信任。
* 有人指出，选择把整个应用托管在 Convex 上时，平台最终会接触远多于一条项目描述的数据。
* 一位做企业 AI 的读者希望代理技能像手机应用一样，在运行前显示能访问哪些数据、又能发送到哪里。
