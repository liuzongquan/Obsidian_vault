---
title: "张锦添@浙江大学 - Cortex：让AI智能体把经验沉淀为长期参数记忆"
source: "大模型智能"
category: "人工智能"
score: 82
published: "2026-11-26T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557826&idx=1&sn=f2e329ccbb034ffec2b9848da92c7d11"
tags: ["Cortex", "参数记忆", "智能体"]
---

# 张锦添@浙江大学 - Cortex：让AI智能体把经验沉淀为长期参数记忆

浙大张锦添提出 Cortex，将任务经验经上下文蒸馏写入模型长期参数记忆，撤掉文档后新 API 任务 pass@1 从 25.3% 升至 57.4%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557826&idx=1&sn=f2e329ccbb034ffec2b9848da92c7d11)

## 内容

MLNLP 2026-11-26 00:00 吉林

以下文章来源于：MLNLP

**MLNLP**

MLNLP社区的愿景是促进国内外自然语言处理学术界、产业界和广大爱好者之间的交流和进步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cf67aa5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTzyrQCPM1iceZeAoSHa96ibtrPd7nbEEpgb9LFpiaeepRqRPVpk9Jibg2UtoZW4QibpR8N3sLLLMJLRQNevLPSvEd8R6jvYAeooqtDw%2F0%3Fwx_fmt%3Djpeg)

本期MLNLP学术Talk邀请了浙江大学四年级博士生张锦添在2026年11月28日9:00-10:00为我们带来“Cortex：让AI智能体把经验沉淀为长期参数记忆”的主题报告。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e8a9639&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNktgyhicnl86bnSDZIx7NUyseN9rGMKrOITqiacGeLhQBOVaIatj7iaenjWSrfWZlhL5bF4d9WYBAqhw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D0)

**MLNLP**社区是国内外知名的机器学习与自然语言处理社区，受众覆盖国内外NLP硕博生、高校老师以及企业研究人员。

**社区的愿景**是促进国内外自然语言处理，机器学习学术界、产业界和广大爱好者之间的交流和进步，特别是初学者同学们的进步。

**MLNLP学术Talk**是**由MLNLP社区 和 中国中文信息学会青年工作委员会 联合**举办的学术交流活动，旨在邀请一线青年学者分享最前沿的技术，期待最精彩的思想火花碰撞。

本期MLNLP学术Talk邀请了浙江大学四年级博士生张锦添在2026年11月28日9:00-10:00为我们带来“Cortex：让AI智能体把经验沉淀为长期参数记忆”的主题报告。详细信息如下：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=61858bd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7BxhJyPChM0RprCaC3GHK3SUcvJ4pdNAv2AQWI88LOLF8gx5mIxyExL2ahgNE4DsZzqhZDK2Yd23BnxJX3erGibfIhfrt69Rqiam8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

本次活动组织者：卢俊宇、涂耿、王凯锐

战略合作伙伴：腾讯

1

**讲者简介**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=851c0cfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQic4DKeYh7BwjJYQ4AVUzKsgxcMuJlO7x9xG4Ln7iasucmIAPoU0Wg90qEJ1RBibs9dVPPweY8AA32LNQ2Z9HI84SEHwMYZ097zv1p4ZORsic9A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

张锦添，浙江大学四年级博士研究生，导师为张宁豫老师。研究兴趣包括大语言模型，智能体。曾在 ACL、ICLR、EMNLP 等顶级会议上发表论文若干，谷歌学术引用一千四百余次。曾在 Antgroup Ling, Bytedance Seed 实习。主导 Github 项目累计 8k stars。

2

**报告摘要**

智能体能够从任务中获得新知识和有效策略，但这些经验通常只停留在当前上下文中，难以影响后续行动。本报告介绍 Cortex，一种将任务经验沉淀为长期参数记忆的方法。Cortex 从文档或任务记录中构造未来可能遇到的问题，通过上下文蒸馏将经验写入模型，并结合历史复习减少持续更新中的遗忘。实验覆盖工具学习、智能体任务和事实更新等场景。在新 API 学习任务中，模型撤掉文档后，平均 pass@1 从 25.3% 提升至 57.4%，保留率达到 97.6%；在 50 次连续事实更新中，Structural 版本达到 88.9% 的巩固率和 99.8% 的保留率。报告还将讨论参数化记忆的设计，以及 Cortex 对智能体持续学习和递归自我改进的启示。

3

**主持人介绍**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd85ba40&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQic4DKeYh7BxsqM7lOt0frSjppkSQK3lqb4ciam6rUfYKicKd7YrrxoH5w75PXiaYALOaibe9ANNwCnZkJicIqhe3PMOmvjqnegcics39vTziaJEJeE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

卢俊宇，大连理工大学计算机学院四年级博士生，导师为林鸿飞教授，入选2025年度中国科协青年科技人才培育工程博士生专项计划。研究方向包括大模型安全和仇恨言论检测，以第一作者身份在 NeurIPS、ACL、SIGIR、TASLP 等人工智能国际顶级会议以及期刊上发表论文多篇，并担任相关会议的审稿人。参与SemEval、NLPCC等多项国际语义评测并获得一等奖。

4

**直播平台**

**视频号**

**B站**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc7f80b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXQIcm2zHCNl8Fj1gibiag8glibGa62l1iahVh8SYtszPEXic8ckS2iacZc6Zo1JSgRxvq9kjVWmDSmKvHcXx1I2J7ksA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26random%3D0.6263618488776701%26random%3D0.8234332363649424%23imgIndex%3D4)

## 关于我们

****MLNLP**社区**是由国内外机器学习与自然语言处理学者联合构建的民间学术社区，目前已经发展为国内外知名的机器学习与自然语言处理社区，旨在促进机器学习，自然语言处理学术界、产业界和广大爱好者之间的进步。

社区可以为相关从业者的深造、就业及研究等方面提供开放交流平台。欢迎大家关注和加入我们。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdba5a0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FnJZZib3qIQW7C30ENdIvwgnBmylorcfa4XfgvyichrjJDqGxqDkm7nUQibQrxaVJhXHiaXXbFf7x23t5P2S4PrQwFA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=bcc4ca62&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557826%26idx%3D1%26sn%3Df2e329ccbb034ffec2b9848da92c7d11)
