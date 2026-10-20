---
title: "“40年来没玩过这么好玩的电脑！”DHH演讲引燃深圳GOSIM：25年未变的系统该变天了"
source: "AI科技大本营"
category: "人工智能"
score: 74
published: "2026-10-19T20:25:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247590891&idx=1&sn=9f3052e725c12149e6f74b8b16a6a500"
tags: ["DHH", "Omarchy", "Agent"]
---

# “40年来没玩过这么好玩的电脑！”DHH演讲引燃深圳GOSIM：25年未变的系统该变天了

DHH在GOSIM深圳演讲，称对AI看法逆转，并介绍面向Agent的Linux发行版Omarchy。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247590891&idx=1&sn=9f3052e725c12149e6f74b8b16a6a500)

## 内容

GOSIM 2026-10-19 20:25 北京

以下文章来源于：CSDN

**CSDN**

关注技术世界的前沿动态，深入挖掘其背后的技术趋势与实践方法，助力技术人把握时代机遇。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28622fc5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjExocKQY5DD0mYRMMv2IrzT3qbHrO0GF8w97zibibK4BXFNnSxDot5Bdqlv29zE9OhK6GZPgtHZOZ3baYAWVXqibPPpV4QgCDFq8PE%2F0%3Fwx_fmt%3Djpeg)

要让中国用户在使用 Omarchy 时的开箱体验，与全球任何地方一样行云流水。

“在美国，只有 30% 的人相信 AI 会让周围变好；而在中国，这个数字是 93%。”

整理 | 王启隆

出品 | GOSIM

在当代开源软件的历史上，David Heinemeier Hansson（DHH）既是传奇，也是异类。

二十年前，他创造了影响一代 Web 开发者的 Ruby on Rails，教会了全球程序员如何用优雅、带有强烈个人主见（Opinionated）的代码去对抗繁琐与平庸；过去的数年间，他更是硅谷最著名的“数字主权”捍卫者——为了捍卫软件自由，他率领 37signals 拔掉公有云的插头自建机房，为了反抗 30% 的平台抽成而与苹果 App Store 展开史诗级的抗争。

在很多人的印象里，DHH 代表着传统手工艺时代程序员最后的骄傲：崇尚手写代码的美感，对一切工业化的快餐技术嗤之以鼻。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5bcf936e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEykScqkbxEpVgOE0Q2HN8SwOsUGGuGiaSoAEshAfJX2l4xg9zh7ufZjcpDlxBNoyyGgfWlkibdog8AD8S9k9AqN7uHpsp6qibGmvs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**由全球开源创新汇（GOSIM）主办的 GOSIM Shenzhen 2026 上，应 GOSIM 组委会的盛情邀请，DHH 欣然接受邀约，远涉重洋来到中国，站上了深圳的主会场大舞台。**

**现场上午的主会场座无虚席，整个外场更是直接被挤成了晚高峰现场。热情的开发者们举着各种贴满贴纸的笔记本电脑，DHH 被里三层外三层的人群簇拥着，看终端配置、聊系统架构、签名合影。**

**在这个被智能体（Agent）彻底重塑的秋天，这位曾经最挑剔的代码纯粹主义者做出了一个惊人的转身。**

他不仅坦然承认了自己在过去一年里对 AI 认知的颠覆性“反转”，更抛出了一句震惊全场的宣言：**40 年来，他从未在计算机上体会过如此巨大的乐趣；而现在，整整 25 年未曾动摇的桌面操作系统格局，终于迎来了推倒重来的契机。**

以下是 DHH 在 GOSIM Shenzhen 2026 上的主题演讲《Omarchy：打造美观、有趣且面向 Agent 的 Linux》的**完整中文实录**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f13ba597&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEyYO92xOLHZ2icqnS8XXEFqUYoOQkYKMM8jROkw7ic0lZjuIApu1oVqUBcuuQPicqTwqL5YeBnQloNYnjeibgb3jGtJsia6VTQRPVqM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

### 一年之前的我，根本不信任 AI

很高兴能来到这里。不仅是因为来到了中国，更是因为能在此时此刻来到中国。**这是自微处理器芯片发明以来，计算机科学领域最令人振奋的时代。**

在如今这个 Agent 时代，眼前所能实现的一切让我彻底着迷。而这一切的加速爆发，距今甚至还不到一年。

如果去年有人邀请我来，我大概会摆摆手说：*“唉，我对 AI 没什么感觉。我其实很讨厌 VS Code 里的代码自动补全。拿来查查指令、翻翻文档也许还行，但我根本不放心让它来跑我的代码，更别提让它替我写代码了。”*

但短短一年的时间，变化实在太大了。

随着去年 11 月 Opus 4.5 的发布，不仅前沿闭源模型在飞速演进，开源权重模型也在加速狂奔，整个世界彻底变了样。

而且我必须承认：**我用电脑这么多年，从未像现在这样觉得如此好玩。**

我大概从五岁起就开始玩电脑了——说是“工作”可能有点言过其实，其实就是摆弄。四十年前，我得到了一台 Amstrad CPC 464，自那以后我就彻底爱上了计算机这台机器。在那整整四十年的漫长岁月里，带给我最大快乐的始终是创造：在脑海里萌生一个想法，然后亲眼看着它在屏幕上变成现实。

正因如此，我当年才去学了编程。这中间我折腾了好几次，我从来不是什么天生的编程奇才，足足试了三次，才真正开窍懂得怎么写程序。但一旦开了窍，我就彻底沉迷进去了。这才有了后来的 Ruby on Rails，有了过去二十年里为互联网构建各种产品的经历。

然而，在这么长的时间跨度里，**没有任何一个时刻，比身处眼下这个 Agent 时代带给我更多的纯粹乐趣。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

### 30% 对 93%：一种完全不同量级的热情

当我在欧美谈论 Agent 时代时，其实有些费劲。

尤其是很多开发者，他们对 Agent 时代究竟会给自己的职业、前途和整个行业带来什么，感到极其迷茫和不安。

**我看到过一项民调数据：在美国，只有大约 30% 的人相信 AI 会对自己身处的大环境带来积极影响。这个比例非常低，大家普遍缺乏乐观情绪。 但在同一份调查中显示，在中国，有 93% 的人对 AI 和 Agents 能带来的改变充满期待。这完全是两种不同量级的热情，也是我接受邀请来到这里最感振奋的原因。**

当然，在中国谈论 Agent 时代，最让我感到震撼、或许也让不少西方人意外的一点是：**全球顶尖的开源权重模型，均出自这里。**

而且它们不仅是“作为开源模型很优秀”，而是放在全行业的整体水平里看，都同样顶尖。

今年春天，我把 **Kimi k2.5** 当作我的主力模型用了整整一个月以上。我极其喜欢它，尤其喜欢它的生成速度。当时主流的前沿模型输出速度大概只有每秒 30 到 40 个 token，而 Kimi k2.5 却能飙到每秒 200 个 token——**那种感觉，就像是提前拿到了通往未来的门票，提前窥见了未来的模样。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c991c06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FS1iaf4GgGjEwMpxgQjvkOyqianRibgW4TbXPCuERbeI2icaXSMCvF2EdRj6RiajZj1671Ds5FMsMN3cfyvficuibBG4uLq55LrJuTTMyacVT0Hxaib4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)**

让我感到兴奋的不仅是开源权重模型本身，而是整个 Agent 时代：我们究竟能用它来做什么？我们能创造什么？能颠覆什么？现在又有哪些过去不敢想象的事情变成了现实？

对我而言，眼下最激动人心的一种可能，就是：**整整 25 年来，新一代桌面操作系统第一次迎来了破局的契机。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

### 大厂的 AI 让我失望

2001 年，苹果发布了 OS X Cheetah——Mac OS X 的第一个正式版本。

大约在 Beta 4 版本的时候，我从 Windows 阵营倒戈转到了 Mac。那是一段让人兴奋不已的日子，因为在此之前，我只是个勉为其难的 Windows 用户。我从来没有真正喜欢过 Windows，我只是觉得自己别无选择，不得不去用它。

后来突然有了替代品，令人倍感振奋。当时苹果张开双臂积极地拥抱开发者群体，甚至热情地高呼：*“我们基于 BSD 构建，它几乎就跟 Linux 一样。我们是开放的，来和我们一起构建生态吧！”*

然而，二十年的时间，足以让一切面目全非。

今天的苹果，早已不再是我当年投奔时那个拥抱开放的公司了。**事实上，他们已经演变成了一座层层设限的收费关卡（Tollbooth）。**

五年前我推出全新的独立邮箱应用 HEY.com 时，为了让应用能顺利上架 App Store，经历了一场极其痛苦、筋疲力竭的拉锯战。在开放的互联网上用开源软件自由构建了这么多年之后，这种处处受制于封闭规则的遭遇，让我觉得完全无法接受。

但最痛苦的地方在于，这种窒息感在过去似乎逃无可逃。全世界的软件开发者能怎么办呢？你只有两个选择：要么用 Windows，要么用 Mac。如果两个地方都让人无比难受，我们又能去哪儿？

好吧，你确实可以说“那换回 Windows 呗”……**但我根本不想那么做。**

坦白讲，许多人对这套商业 AI 方案是失望的。一颗独立的 Copilot 物理按键被塞进全世界每台电脑的键盘，但实际交付的体验却乏善可陈，根本谈不上真正好用。这种生硬的捆绑，在很大程度上挫伤了普通大众对 AI 普及的热情。美国那些并不乐观的民调数据——为什么只有 30% 的人对 AI 抱有期待——在我看来，这其中很大一部分原因，就是大家最先接触到的商业落地产品，并没有真正打动他们。

所以我对大厂主导的这些东西毫无兴趣。真正让我血脉偾张的，是全新的替代方案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

### Linux 等了 30 年的桌面革命

从某种意义上说，我过去一年倾注心血打造的 Linux 发行版 **Omarchy**，并不是什么崭新的发明。

Linux 诞生于 1991 年，Linus 本人维护这套系统也已经超过 30 年了。**但在当下的 Agent 时代，Linux 终于做好了在桌面端大放异彩的准备。**

这正是 Omarchy 的终极使命：**为所有人提供一个真诚、开放、令人兴奋的替代方案，彻底挣脱 macOS 和 Windows 的枷锁。**

你可以把它装进自己的电脑里，以一种真正令人心动且契合实际工作流的方式去驾驭 Agents——而不是像面对 Copilot 那样，满脑子想的都是怎么在系统设置里把它彻底禁掉。

顺便提一句，大家现在可以访问 **omarchy.cn**。我们刚刚推出了全面更新的中文官方网站，应该就是昨天刚刚上线的。我把代码合并了进去，与我们这边的合作伙伴共同完成了全部部署。

这也是我来到这里感到如此兴奋的另一个原因。

在美国推广 Omarchy 时，我不得不四处登门拜访各个大公司：*“求求你们，愿意帮帮 Omarchy 吗？能给我们提供点支持吗？这真的很酷。请听我向你们解释，为什么一款面向 Agent 时代的操作系统如此重要……”*

**但在中国，完全不是这样。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3231740&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEzlHvKMicVevla4MU8GFNFcFUcpDHd4ZjVKT9Hsd9cAUBygpHCembeUhJcAaIHcqZqsCEGlu7runQ3bHGceEvPn0THRjuXzADNk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)**

阿里云的飞飞（李飞飞博士）直接给我发来了一封邮件：**“我们对 Omarchy 非常感兴趣。能合作吗？我们能不能一起做点事情？”**

答案当然是：太可以了！

就在几周之后，我们正式宣布阿里云成为 Omarchy Linux 发行版的创始企业赞助方——致力于把 Omarchy 操作系统带给中国的每一位用户，无论身处何方。

阿里云加入的是一个非常强大的阵营。目前我们拥有四家主要的创始企业赞助商：**Meta 超级智能实验室（Meta Superintelligence Labs）、DigitalOcean、SpaceX / xAI，以及阿里云。**

前三家都是我挨个敲门求来的：“请来帮帮我们吧。” **而阿里云从一开始就看清了时代的走向，并主动深度参与。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1f2214d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0jqAkXB2hEohZkOqYzXVsmJtnNRQncYh54ZQOpcC5ZGSicYFgtBZP4w%2F640%3Fwx_fmt%3Dpng)

### 亿万富翁与在校学生，改同一份代码

阿里云加入的，也是一个极其酷炫的极客圈子。

我们在美国经常开玩笑说，Omarchy 是一个**“寡头（Oligarchy）发行版”**。我敢向你们保证，给 Omarchy 出钱出力的亿万富翁，比人类历史上任何一个 Linux 发行版都要多！

当然，这些人里有些恰好是我的私人好友，另一些则是对 Windows 和 Mac 之外的第三种选择——一个真正的开放自由替代方案——充满了狂热。

能和这群人并肩作战感觉棒极了，因为这正是开源最迷人的内核：**无论你是亿万富翁，还是刚入门的在校学生，大家都可以坐在一起，给同一块软件提交 Pull Request，一起让它变得更好。**

事实上有好几位顶尖科技公司的创始人，已经为 Omarchy 亲手写了代码。

Shopify 创始人兼 CEO、也是我多年的好友 **Tobi Lütke**，目前就在 Omarchy 的核心团队里。他为项目贡献了海量的代码，我们下一个系统版本即将搭载的全新截图引擎 **OmaSnap**，就是他自己亲手一行行敲出来的。

Coinbase 创始人 **Brian Armstrong**，前几天刚刚为 Omarchy 开发了他们公司的专属面板，这套组件同样会直接集成在下一个官方版本里。这简直酷毙了。

同样很酷的是，就在几天前，我亲自合并了一个重磅 PR：**为 Omarchy 带来了 50 种语言的原生支持，其中最重要的就是中文。**

不久之后，大家就能直接下载到专门为中文环境预配置的 Omarchy ISO 镜像。不仅系统界面全中文，所需的中文拼音输入法模型也全部预装妥当。我们还会针对中国开发者日常最高频使用的一流桌面应用程序进行深度适配与预装，进行专门的针对性调优。我们要让中国用户在使用 Omarchy 时的开箱体验，与全球任何地方一样行云流水。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=944298c6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEyFrTWhVlksibafl00pfS02NEvcGVQb9pHB0CDAyWOhCBibHDia8vxg1SrXOIMMW6BWIwNXykKFWsW6vUuYN8zMkETlia6OfS1PyF0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

而我对这套系统的体验标准始终只有一个：**掀开笔记本电脑屏幕，啪（bam），立刻进入战斗状态。**

我们不要再让开发者花上半个小时、甚至折腾大半天去配置开发环境、搞各种依赖和驱动。**不，30 秒——这就是一套现代开发系统应有的启动成本，多一秒都不可接受。**

当然，也是我来到这里最感振奋的核心——**Agents，已经全面内生铸造在 Omarchy 的骨髓之中。**

正如人们常说的那样，我们向所有人发出邀请去“做出很酷的东西”——无论你是一个桌面主题、一款独立软件、还是一个自动化工作流插件——Omarchy 内部都已经预置并打通了可以直接配置调用的 Agents。

以上只是 Omarchy 的一点初步全貌。我知道台下今天已经有一些开发者提前在笔记本上装上了 Omarchy，而那些还没有体验过的朋友，我真诚地希望你们能给它一次机会，上手试一试。

非常感谢 GOSIM 邀请我来到中国，这是我莫大的荣幸。谢谢大家！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7053c5f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMEd7JV6oohKJ9SgkGkTiaBZrGggH6QSVG8H5WfZpfYbcGVO12h6PPfQ%2F640%3Fwx_fmt%3Dgif)

GOSIM 系列阅读：

▶ [当智能体写下大部分软件，人如何保有判断与责任？AI Vision Forum 开启 GOSIM Shenzhen 2026 序章](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247837140&idx=1&sn=1b4ac2d097f7d6399b929f5d78376aa8&scene=21#wechat_redirect)

▶ [AI重塑OS，开源生态再进化！直击GOSIM Shenzhen 2026首日](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247837157&idx=1&sn=701e081bf35513fff2ad003d6336af34&scene=21#wechat_redirect)

RSI 正从概念走向真正的技术竞赛。11 月 20—21 日，2026 奇点智能技术大会「大模型技术：从 Agentic Scaling 到 RSI」专场，将邀请一线研究者与工程专家，围绕 Agentic Scaling、RSI、自进化闭环、持续学习、AI 制造 AI 等关键问题展开分享。同时，我们整理了 《RSI（递归自我改进 / 自进化）前沿研究资料包》，汇总 OpenAI、Anthropic、Google、DeepSeek、智谱、Kimi、阿里等最新论文、官方技术报告与研究出处。

👇 扫描下方海报二维码，领取 RSI 前沿资料包，并了解专题参会详情。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fb91fcd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiaM6L8b5B1GlzvJhSfdrG12FWZRK7dY90AsBl4ibEjW3icicNVhS64WwzIMnXLtGz82pur2dol2IibLHylmmSvSzWMWTwZj8PL9jSrus5obr6VFI%2F640%3Fwx_fmt%3Djpeg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d772e545&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4NDQwNTI0OQ%3D%3D%26mid%3D2247590891%26idx%3D1%26sn%3D9f3052e725c12149e6f74b8b16a6a500)
