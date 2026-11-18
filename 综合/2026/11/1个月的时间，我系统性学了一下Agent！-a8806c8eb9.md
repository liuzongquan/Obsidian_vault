---
title: "1个月的时间，我系统性学了一下Agent！"
source: "架构师之路"
category: "综合"
score: 70
published: "2026-11-18T09:31:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981947&idx=1&sn=128fa2360c75ab794e8ba8b1659ad668"
tags: ["Agent架构", "上下文工程", "学习笔记"]
---

# 1个月的时间，我系统性学了一下Agent！

作者用一个月系统学习Agent原理与架构，输出12篇笔记，覆盖上下文工程、工具调用与工程化落地。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981947&idx=1&sn=128fa2360c75ab794e8ba8b1659ad668)

## 内容

架构师之路 2026-11-18 09:31 北京

将在11月18日 21:00 直播

10月份，我想系统性学一下，Agent原理与架构。

如何学习，效率是最高的？

1. 射目标：一个月搞定。

2. 立刻行动：跳过情绪，直接开始。

3. 输出倒逼输入：动手写agent，并整理文字。

期间，输出了12篇文章。

基础知识（01-02）：模型没有记忆，上下文窗口就是天花板，幻觉是机制不是bug。

[大模型没有记忆，token就是钱，上下文窗口就是天花板（1/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981757&idx=1&sn=d396cf85e59db15a711c286cd8bab0c1&scene=21#wechat_redirect)

[你猜，大模型为什么会「幻觉」？这其实就是它的机制！（2/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981784&idx=1&sn=176e289fd80fa888d432e7ce83c7f8fe&scene=21#wechat_redirect)

上下文工程（03-04）：上下文是稀缺资源，短期靠上下文，长期靠外部记忆。

[上下文是稀缺资源，Agent的上下文里，究竟要放哪些东西？（3/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981794&idx=1&sn=34c80a490ba2ce49fa6b95b4d7bf8c50&scene=21#wechat_redirect)

[Agent的长期记忆要怎么做？RAG是不是最好的选择？（4/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981812&idx=1&sn=72e10c46b44d97a9850a89c22c617002&scene=21#wechat_redirect)

Agent核心（05-08）：Agent是个二重循环，工具是Agent的手，skill沉淀的是Agent的know-how。

[做个Agent，首先得知道什么是Agent！（5/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981818&idx=1&sn=de45e1e5b54bc00fb6994757b632ba05&scene=21#wechat_redirect)

[为什么说工具是 Agent 的手？工具的入餐出餐决定工具的效果！（6/12，长文慎入）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981823&idx=1&sn=2ba9cf9509327c53be8154da49615019&scene=21#wechat_redirect)

[Agent架构，know-how怎么设计？（7/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981833&idx=1&sn=ed65f0732850590ba7ba05db1c6f89d3&scene=21#wechat_redirect)

[究竟什么时候该拆subagent？其实，大部分时候不该拆（8/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981838&idx=1&sn=f9827ad5405d6fec9209d9adf65e1ffe&scene=21#wechat_redirect)

工程化落地（09-11）：Agent验收要有标准，安全防线必须建在模型之外，用清单逐项评审。

[如果你做了一个垂直Agent，如何评估它的好坏？（9/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981845&idx=1&sn=c91d9e508e8403036de2a9d9dcda9186&scene=21#wechat_redirect)

[Agent架构，安全和成本，如何设计？（10/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981851&idx=1&sn=74049836f6c78a941bfdce90d17d78af&scene=21#wechat_redirect)

[如何用一张验收清单，评估一个真实的Agent系统？（11/12）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981858&idx=1&sn=9292a1f92cb4881fa0f4ca0584a2837e&scene=21#wechat_redirect)

收官（12）：工具是买来的，资产是沉淀的，把团队规范沉淀为Agent资产。

[为什么个人AI提效容易，而团队AI提效却这么难？（12/12，文末有惊喜）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981863&idx=1&sn=02f417c71381b061fa6b646fc480248e&scene=21#wechat_redirect)

有童鞋问，大神，能分享一下你学习Agent的过程吗？

我不是Agent大神，只是看了下Anthropic官方指南，结合自己的SDD场景，做了一个mini-agent而已。

于是乎，把自己学习过程整理了一下，变成四次直播，分享分享：

1. 学到的知识；

2. 编写的sdd-site-agent代码（含架构图）；

3. 生成代码的提示词；

4. 一个月的心路历程。

欢迎对AI编程，对Agent内核感兴趣的童鞋参与。欢迎预约，一起来玩。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1e9fff55&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651981947%26idx%3D1%26sn%3D128fa2360c75ab794e8ba8b1659ad668)
