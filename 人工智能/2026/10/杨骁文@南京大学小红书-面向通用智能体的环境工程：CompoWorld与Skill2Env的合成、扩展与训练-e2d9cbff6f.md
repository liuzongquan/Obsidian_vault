---
title: "杨骁文@南京大学小红书-面向通用智能体的环境工程：CompoWorld与Skill2Env的合成、扩展与训练"
source: "大模型智能"
category: "人工智能"
score: 71
published: "2026-10-24T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557578&idx=1&sn=7feb43d8ec7f91a71971fbea2d590c37"
tags: ["CompoWorld", "Skill2Env", "智能体环境"]
---

# 杨骁文@南京大学小红书-面向通用智能体的环境工程：CompoWorld与Skill2Env的合成、扩展与训练

MLNLP 学术Talk 预告：南大杨骁文介绍 CompoWorld 与 Skill2Env，围绕环境合成、扩展与训练构建通用智能体环境。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557578&idx=1&sn=7feb43d8ec7f91a71971fbea2d590c37)

## 内容

MLNLP 2026-10-24 00:00 吉林

以下文章来源于：MLNLP

**MLNLP**

MLNLP社区的愿景是促进国内外自然语言处理学术界、产业界和广大爱好者之间的交流和进步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35ea5d68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTyiaSlgzb8z1YhUE8BvMTN0zYDWoOotOfZQOrdR9OpV10yq6o5f4VAdj4PO4qd2RCkw1YGXuXOmjKdxXozktMv60C6vfodzPQIg%2F0%3Fwx_fmt%3Djpeg)

本期MLNLP学术Talk邀请了南京大学LAMDA实验室博士研究生杨骁文在2026年10月24日9:00-10:00为我们带来“面向通用智能体的环境工程：CompoWorld与Skill2Env的合成、扩展与训练”的主题报告。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8a9639&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNktgyhicnl86bnSDZIx7NUyseN9rGMKrOITqiacGeLhQBOVaIatj7iaenjWSrfWZlhL5bF4d9WYBAqhw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D0)

**MLNLP**社区是国内外知名的机器学习与自然语言处理社区，受众覆盖国内外NLP硕博生、高校老师以及企业研究人员。

**社区的愿景**是促进国内外自然语言处理，机器学习学术界、产业界和广大爱好者之间的交流和进步，特别是初学者同学们的进步。

**MLNLP学术Talk**是**由MLNLP社区 和 中国中文信息学会青年工作委员会 联合**举办的学术交流活动，旨在邀请一线青年学者分享最前沿的技术，期待最精彩的思想火花碰撞。

本期MLNLP学术Talk邀请了南京大学LAMDA实验室博士研究生杨骁文在2026年10月24日9:00-10:00为我们带来“面向通用智能体的环境工程：CompoWorld与Skill2Env的合成、扩展与训练”的主题报告。详细信息如下：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9ac9773&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQic4DKeYh7Bx2iceY5UcuiblMo7sEQm06l8ibQPIDj0uQMKgOU1gWnH52yo001Ck3jQwgQrxzjf8W4B8HjHjmax1lZRnBFDfRdYXCT7PYPmDqHo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

本次活动组织者：姚云志、王奕辰、张宸源、涂耿

战略合作伙伴：腾讯

1

**讲者简介**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd9252cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7Bw51G08x9TgfZHRhVjFAG6iaFZbcTKeugNJNjhBt2wqfO6rJcB2SIqUG54HnpaH5wO6185OuabjxvlUtQAI3CuM8rrrT22Nlaq8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

杨骁文，南京大学人工智能学院四年级直博生。师从李宇峰教授，LAMDA实验室，目前在小红书Allspark团队实习。主要研究方向为大语言模型的推理与规划和神经符号学习，目前重点关注数字世界通用智能体的训练和评估。在顶级会议如ICML、ICLR、AAAI等发表论文十余篇。邮箱：yangxw@lamda.nju.edu.cn

2

**报告摘要**

如何持续构建丰富、可执行且可验证的交互环境，是提升通用智能体能力的关键问题。本次报告将以我们提出的CompoWorld与Skill2Env两项工作为核心，围绕“环境合成（Synthesis）—规模扩展（Scaling）—能力训练（Training）”三条主线，介绍面向通用智能体的环境工程。在环境合成方面， CompoWorld则构建具有显式状态与工具接口的基础环境，为跨环境组合提供支撑；Skill2Env从技能资源出发，将能力需求转化为可执行、可验证的任务环境。在规模扩展方面，CompoWorld通过基础环境的组合拓展任务空间与交互复杂度，形成两种互补的扩展路径；Skill2Env通过大规模技能库以及能力导向的任务难化提升环境多样性和挑战性。在能力训练方面，报告将介绍两项工作如何利用环境采集交互轨迹、开展监督微调，以及如何进一步支持强化学习。

3

**主持人介绍**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e7fa4ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQic4DKeYh7BynHL98FU5fdSgpfsfzVtH2vZicibQhTThrvE9dsUg1k0S7zicQKiboBNsDfdGp8bVVsf4bibmWkGRHlSNX877gMwwibvEJMrGzH0hHo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

姚云志，浙江大学博士生。师从陈华钧教授与张宁豫教授。主要研究领域为知识增强、语言模型可解释、知识编辑，在Nature Machine Intelligence，NeurIPS、ACL、EMNLP、SIGIR等顶级会议与期刊发表论文。个人主页：<https://yyzcowtodd.cn/>

4

**直播平台**

**视频号**

**B站**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc7f80b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNl8Fj1gibiag8glibGa62l1iahVh8SYtszPEXic8ckS2iacZc6Zo1JSgRxvq9kjVWmDSmKvHcXx1I2J7ksA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26random%3D0.6263618488776701%26random%3D0.8234332363649424%23imgIndex%3D4)

## 关于我们

****MLNLP**社区**是由国内外机器学习与自然语言处理学者联合构建的民间学术社区，目前已经发展为国内外知名的机器学习与自然语言处理社区，旨在促进机器学习，自然语言处理学术界、产业界和广大爱好者之间的进步。

社区可以为相关从业者的深造、就业及研究等方面提供开放交流平台。欢迎大家关注和加入我们。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdba5a0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FnJZZib3qIQW7C30ENdIvwgnBmylorcfa4XfgvyichrjJDqGxqDkm7nUQibQrxaVJhXHiaXXbFf7x23t5P2S4PrQwFA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a67bc3ef&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557578%26idx%3D1%26sn%3D7feb43d8ec7f91a71971fbea2d590c37)
