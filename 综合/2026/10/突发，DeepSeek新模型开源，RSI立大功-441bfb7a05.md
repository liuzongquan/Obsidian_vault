---
title: "突发，DeepSeek新模型开源，RSI立大功"
source: "PaperAgent"
category: "综合"
score: 85
published: "2026-10-18T00:01:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a"
tags: ["DeepSeek V4.1", "RLSF", "Search Fetch API"]
---

# 突发，DeepSeek新模型开源，RSI立大功

DeepSeek 发布并开源 V4.1-Flash-1017，首次公布自反馈强化学习 RLSF，并开放自研搜索 API，11 项基准全面上涨。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a)

## 内容

PaperAgent 2026-10-18 00:01 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ede48021&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAGY8dc18W6R4rzNxK0fBmb5nFg4ByQR2Psiafibibycgw3hDia4z1LtGwFTBIDKHsWa6jibvxv9gGQIjpKibpDNuibzUKtYEl6X64Zww%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

刚刚，DeepSeek官宣发布并开源**DeepSeek-V4.1-Flash-1017**，并首次官宣了一项新技术：**RLSF**（Reinforcement Learning with Self-Feedback）。一个RSI神器，来自字节豆包

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea9f4d25&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCXRKYf8wlGVyA2v5VtiaTXONfTm0hHvsaia3ZANKPgGtI1IUfuHAWF5yZHgLXuwTNSDO2zibpryoBxfFbrYibqBo7rDc0ejtb7xRM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这次，自研搜索引擎的 **Search & Fetch API** 全面开放，$0.75 / 千次——这台引擎每天已经在内部扛数亿次请求。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5972436b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCCj8zvrsJEaGdPbvmVCPnysN3JwH18CSDtPq2IicUibPsnYbVByB5ziaibiabxqZdELeFFSxl2edtiaVmiaWxv2ibS8vueJwXfYdvVibuI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

官方给的口径这只是一次**minor update**，但reddit社区的反应是：“**wtf wow**”，“Proceeds to **obliterate GLM5.3, Kimi K3 and GPT5.6 Sol**”。

![官方基准对比表](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdf63f04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwArtEVwqcmVDPbsqusf7GAU22uuhN0O0r2j4hficlJ0K8E1sIybnbw9ZO8aYHay00icWv3QIW3q1MF6ib4ibia7ZQEEjzzMU3MnRgfo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

官方基准对比表

**11 项基准，全部上涨，更强的分数、更快的完成速度、更短的输出**——性能与成本的帕累托改进。

*意味着 Agent 跑同一个任务，账单直接变薄*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23cce703&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwBVTxa23KbAuy9qUVXsX9ANdPNUrD95SUHFEia9Q4YmfhoGUPEXHjnyic6pypWLnm87c3tee15AshwyD8ibMCutYOof2lbmDic23Yk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## RLSF：自反馈强化学习

本次，官宣推文里最容易被忽略、但最关键的一句原文：[Anthropic公开内部代码审查最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512717&idx=2&sn=a1abfabd57c32b9bc3da19c96cf4aa4d&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=008abd95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBT1MSkbAibeqQIJZzfEq5tELqEUap50lic0NoxjFcdvXF4mAwvoBq63ib0OYXzw3Xs1EPPHmiciaIOMkKfIPdfbTsXSvWkbDgv6Lhw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)
> DeepSeek-V4.1-Flash-1017 uses **reinforcement learning with self-feedback** to improve end-to-end project development — from game creation to 3D modeling.”

要注意的是，**RLSF**在此前**DeepSeek-V4.1-Flash**那篇技术报告通篇没有这个词。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0460b512&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDjhsVjAys4QdbK79CzDIp3SPqZC8W4NvQV2kNsWVRa2jKCArWoicQCyJpDTjkpUdOIvJ2zTLI3HjHmWt82HwNzR7ic5YnBKOIek%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

也就是说，这是 1017 这次后训练更新新引入的机制，**奖励信号具体怎么构造、如何防止自我强化跑偏**，官方都还没有披露技术细节。

不过论文里的 **RL scaling 曲线可**以佐证这条路的潜力：随着 RL 步数累积，DeepSWE、SWE-Bench Pro、Terminal-Bench 全线爬升，且把上下文拉到 1M 后长程任务继续涨。

![论文 Figure 7：RL 训练规模扩大带来的持续提升](https://wechat2rss.bestblogs.dev/img-proxy/?k=28692a68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD5g7epsZy9TZyE2ibFUcAGSbI9JiaHF7bwib8GtE66dclY3m15bMrhuQIHNGXKK6M4D5f0EW4cowUES59M5mChicvEmVAtuhbJRBg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

论文 Figure 7：RL 训练规模扩大带来的持续提升

自反馈强化学习并非 DeepSeek 生造的词，杜塞尔多夫大学团队发表过**RLSF（Reinforcement Learning from Self-Feedback）**技术论文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6835225d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC9kGwMbfibWankLk0yzbwgoT0MNFrhQoVohicW9PsuiazdJpzlt7icF3GxXn7wyRwzMibibhCRib0G1n5a0ElePQHE6fYYYzcznHBU78%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

核心要点三条：

* **奖励来自模型自己**：冻结模型采样多条 CoT 推理路径，按每条答案的 token 置信度排序构造偏好对，再用 PPO / DPO 微调——全程不需要人类标注、标准答案或外部奖励模型

![RLSF 论文 Figure 1：自反馈流水线——不同起始 token 引出多条推理路径，按答案置信度排序成偏好](https://wechat2rss.bestblogs.dev/img-proxy/?k=efc94827&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDQyIiciaIwqmHnpMY2FJ5QQ5e4xZdhlcEOIy0Vl0cicibFK5BvAhTFs4IbQIiamkSds3mGo1SzEWcCY0Y9LoZweISPyHJRNZibqdXh8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

RLSF 论文 Figure 1：自反馈流水线——不同起始 token 引出多条推理路径，按答案置信度排序成偏好

* **一石二鸟**：既修复校准（答错时的置信度从 0.993 降到 0.712，不再”迷之自信”），又提升推理（校准较差的 Qwen 2.5 7B 上，GSM8K 准确率 53.7% → 58.6%）

![RLSF 论文 Table 1：RLSF 与基线在 MultiArith / GSM8K 上的准确率与校准误差对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=029dd3c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDLmdGRaoOgviaet7qgKZfjk6EM5S3tPBGW6jmmicR78xbvicet0oxRNukoIm5RmLBCj4Hs8o1fZhjyI2G6j4eXJIbvtsuR6wysBA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

RLSF 论文 Table 1：RLSF 与基线在 MultiArith / GSM8K 上的准确率与校准误差对比

![RLSF 论文 Figure 3：同一道错题，RLSF 后模型给出更好的解释且置信度明显下降](https://wechat2rss.bestblogs.dev/img-proxy/?k=9164ae86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDicRZF3XHbyy64lM2B1EVu7cJlUD3RITbTfsmlbvhPibYMGnZGWicH3gbvAhZv1aQhtGHNQUq5dL9eQojWnLM9kZh5Jw24CZkbDo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

RLSF 论文 Figure 3：同一道错题，RLSF 后模型给出更好的解释且置信度明显下降

* **适用边界**：对校准差的模型收益最大；但该工作只验证了单轮推理任务，多轮、长程 Agent 场景怎么做自反馈，仍是开放问题

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7df1bbb9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCiczUn8OO0m5eeH7cJj3dtzibDDRbSOwvZK03Lo10xgnOD2iba4PWHjZcdYia8lBZd3evfpKicDiaJuEt0jgG34ibZuiaumBuUnwTToOQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

对照来看，DeepSeek 推文只写了**self-feedback**几个字——是否采用同款置信度奖励、如何在端到端项目开发里构造自反馈信号，只能等后续技术报告揭晓。

落到实际效果，DeepSeek官方也给出了从零造完整项目：3D 建模故宫、网页版赛车游戏、Godot 引擎复刻 Portal 2、以及一个从史前演化到现代的 3D 场景Valley of Ages：

**故宫 3D 建模**

**![](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a)**

**网页赛车游戏**

**![](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a)**

**Godot 复刻 Portal 2**

**![](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a)**

**Valley of Ages 3D 场景**

**![](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512758&idx=1&sn=6ead8fd04368280ab5779536e12cc26a)**

## 写在最后

DeepSeek Harness 需升级到 v0.2.1-rc.1+；Search & Fetch 通过 Harness / Claude Code / Codex 调用，10 月 31 日前免费。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8085038&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCia4wOUZPYtd7vKaicwmvzF6UnKtGw1v1jV5g7VxJT7R79Z0e26KhtsEHrIrhD42b7xjLG64wC2WQxAY47gOKf4D8m9uHzEMgIw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

一次minor update，基准全涨、输出更短、价格不变，还顺手把权重 MIT 开源了。Reddit网友说得好：**It’s the deepseek way.**

![完爆 Grok 4.7，逼近 Opus 5.5/ Gemini 4 Argon 水平](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cec28c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBSQZxzKbNVqNgsqqJrEva55VCXzaMS6tGFU81Q4gfCh1jyPd864Fo1CWE7q8sQLZB8LRInBicjKCkAsficsa0nysUdJ0Dn96ghY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

完爆 Grok 4.7，逼近 Opus 5.5/ Gemini 4 Argon 水平

```
Post-Training Large Language Models via Reinforcement Learning from Self-Feedback  
https://arxiv.org/pdf/2507.21931  
https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017/tree/main
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b4b4582f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512758%26idx%3D1%26sn%3D6ead8fd04368280ab5779536e12cc26a)
