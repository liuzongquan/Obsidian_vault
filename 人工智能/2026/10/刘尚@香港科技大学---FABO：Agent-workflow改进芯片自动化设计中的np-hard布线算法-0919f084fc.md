---
title: "刘尚@香港科技大学 - FABO：Agent workflow改进芯片自动化设计中的np-hard布线算法"
source: "大模型智能"
category: "人工智能"
score: 74
published: "2026-10-17T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557525&idx=1&sn=8baa7037c51ce5d1a8f99624f30435a7"
tags: ["FABO", "芯片布线", "Agent工作流"]
---

# 刘尚@香港科技大学 - FABO：Agent workflow改进芯片自动化设计中的np-hard布线算法

港科大刘尚将分享FABO：用Agent工作流改进芯片自动化设计中的NP-hard布线算法。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557525&idx=1&sn=8baa7037c51ce5d1a8f99624f30435a7)

## 内容

MLNLP 2026-10-17 00:00 吉林

以下文章来源于：MLNLP

**MLNLP**

MLNLP社区的愿景是促进国内外自然语言处理学术界、产业界和广大爱好者之间的交流和进步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c55a7e34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTwKAujJaIb5M4fEv7hkoWE05gGKkUyo9KbCVSdajDKFWuh3tMaklgGXiae3WR9xl0czFoYOf5Yg4eV1NBHhN0ZPSumjjaatyfsI%2F0%3Fwx_fmt%3Djpeg)

本期MLNLP学术Talk邀请了香港科技大学博士生刘尚在2026年10月17日9:00-10:00为我们带来“FABO：Agentworkflow改进芯片自动化设计中的np-hard布线算法”的主题报告。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8a9639&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNktgyhicnl86bnSDZIx7NUyseN9rGMKrOITqiacGeLhQBOVaIatj7iaenjWSrfWZlhL5bF4d9WYBAqhw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D0)

**MLNLP**社区是国内外知名的机器学习与自然语言处理社区，受众覆盖国内外NLP硕博生、高校老师以及企业研究人员。

**社区的愿景**是促进国内外自然语言处理，机器学习学术界、产业界和广大爱好者之间的交流和进步，特别是初学者同学们的进步。

**MLNLP学术Talk**是**由MLNLP社区 和 中国中文信息学会青年工作委员会 联合**举办的学术交流活动，旨在邀请一线青年学者分享最前沿的技术，期待最精彩的思想火花碰撞。

本期MLNLP学术Talk邀请了香港科技大学电子与计算机工程系博士研究生刘尚在2026年10月17日9:00-10:00为我们带来“FABO：Agent workflow改进芯片自动化设计中的np-hard布线算法**”**的主题报告。详细信息如下：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=010163bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7BwTCia8egE7pWWo5kgQxf9o8mqDUJGNHRLW87mbQ2LWHxpNIVA6ncWiat9pR8qEjRSc8VqAJuKh6wdYgrHS2ibhoIczc0eicC4m5O8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

本次活动组织者：王奕辰、蒋官语、张宸源、涂耿

战略合作伙伴：腾讯

1

**讲者简介**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=85bec657&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7BxKJwUe84sYKn2MdRHgxb4uNqcXVDsLxIX0XMacaP7EucaAIwM9p9Mic3PEtW9rCnXZcVXmzEfeHgVY7GY9IxezR7YIicFJibY9ibY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

刘尚，香港科技大学电子与计算机工程系博士研究生，导师为谢知遥教授。主要研究大语言模型与智能体，关注奖励系统、合成数据和 AI 辅助EDA算法发现。以第一作者或共同第一作者身份发表数十篇顶级会议或期刊论文，Google Scholar 引用 1,500 余次，研究成果获 IEEE LAD 2024 最佳论文提名。

2

**报告摘要**

芯片自动化设计涉及许多基础的 NP-hard 优化问题，算法质量直接影响芯片性能与资源成本，具有重要的经济价值。Agent 的发展，为这些经过decades时间研究的问题带来了新的算法发现机会。FABO 聚焦其中的布线优化问题，该问题的previous成熟算法近十年始终是这一问题的 SOTA。我们的 Agent 从该成熟算法机制出发，经过多轮探索发现其结构性局限，并据此提出新的构造，在工业级约 129 万个芯片net上验证了改进效果。在研究过程中，我们发现当前Agent 串行开展研究有两处结构性弱点：容易过早锁定一种思路，后续只在原方向上反复修补；提出方案与检验方案又依赖同一条推理链，早期或非明显误判会严重影响后续实验。基于这些固有机制缺陷，我们探索了支持持续算法研究的多 Agent 工作流。本报告将结合 FABO 的发现过程，分享工作流设计背后的考虑与实践经验，重点讨论这些设计如何影响agent研究方向的探索，以及实验反馈如何推动芯片自动化设计新算法的发现。

3

**主持人介绍**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=33d1ed9f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7ByvZje1HOz1SPInMqEAOf1iaYNlV3l8O2D71lvBBg59sMuGjaDRYCcGw7BRWlAMqghrHd9xicFgaOVficjSGDyg8AJjUTAcoPXWmY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

涂耿，哈尔滨工业大学（深圳）计算机科学与技术学院博士生，导师为徐睿峰教授。获博士生国家奖学金。目前的研究方向为情感计算、多模态大模型。以第一作者发表中科院一区TOP期刊和CCF A/B类会议论文16篇。其中，在IEEE TAFFC发表的一作论文入选ESI高被引论文，另一篇一作论文获2025 IEEE TAI期刊Outstanding Paper Award。主持国家自然科学基金青年学生基础研究项目（博士研究生）。入选中国科协青年科技人才培育工程博士生专项计划，中国电子学会--腾讯博士生科研激励计划（混元大模型专项）。现任第三届CIPS青工委学生委员会主任，曾担任第二十二届YSSNLP学生论坛主席，第四届MLNLP学生论坛主席。此外，长期担任TAFFC、ACL、NeurIPS、ICLR等国际期刊与会议的审稿人。

4

**直播平台**

**视频号**

**B站**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc7f80b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNl8Fj1gibiag8glibGa62l1iahVh8SYtszPEXic8ckS2iacZc6Zo1JSgRxvq9kjVWmDSmKvHcXx1I2J7ksA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26random%3D0.6263618488776701%26random%3D0.8234332363649424%23imgIndex%3D4)

## 关于我们

****MLNLP**社区**是由国内外机器学习与自然语言处理学者联合构建的民间学术社区，目前已经发展为国内外知名的机器学习与自然语言处理社区，旨在促进机器学习，自然语言处理学术界、产业界和广大爱好者之间的进步。

社区可以为相关从业者的深造、就业及研究等方面提供开放交流平台。欢迎大家关注和加入我们。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdba5a0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FnJZZib3qIQW7C30ENdIvwgnBmylorcfa4XfgvyichrjJDqGxqDkm7nUQibQrxaVJhXHiaXXbFf7x23t5P2S4PrQwFA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=732e1c89&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557525%26idx%3D1%26sn%3D8baa7037c51ce5d1a8f99624f30435a7)
