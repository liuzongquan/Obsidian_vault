---
title: "Agent需要复杂记忆吗？不，RAG就够了"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-10-24T10:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512942&idx=2&sn=295a3e81ba8fc8b579d98bc59f6b4592"
tags: ["RAW-RAG", "Agent记忆", "BEAM-1M"]
---

# Agent需要复杂记忆吗？不，RAG就够了

论文提出朴素基线RAW-RAG，在多项长期记忆任务中排名第一，摄入成本显著低于复杂记忆系统。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512942&idx=2&sn=295a3e81ba8fc8b579d98bc59f6b4592)

## 内容

PaperAgent 2026-10-24 10:32 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a445a588&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC39ibicqQ9wmw38WVrLRLAibMfxqiaTV1WGDADBQNuGDa1xicA6Kv79JaJVjws4uRUUAY4fjeRwKhx8PtW2XK6nzQJTsyQ3iayRibPh8%2F0%3Fwx_fmt%3Djpeg)

给长期对话加**记忆**，一定要**上抽取、突变、知识图谱**、聚类这些复杂操作吗？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8449ee6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD29mIiaq0nVYg42z2CfZnliatMOteOWSmwrX78680QGdqIEywXlrA5qEtsyLUAewgANnsRojQhRPoI4HDhNjpTiakgFyXFnUYnp4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**西安交通大学、上海交大、浙大**这论文的回答很直接：**不一定**。

在搭建的一个极其朴素的基线 **RAW-RAG**——只做稠密检索 + 重排序，直接把原始对话历史喂给 Reader LLM——**6 组排名第一**，比最强的 Agentic 记忆系统高出 0.13–5.53 个百分点。

![七种设定下的准确率与摄入成本对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c7780d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBkxXWcEAkib2jYlko7YCgaN5IOM8aN9TVTXnuvl1cyn65ic7Ij1qoUJb7D3dTDOFZoVbb5ibLHIA0GlXEOzbEpkcDRibKy7p9ryG0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

七种设定下的准确率与摄入成本对比

更夸张的是效率：在百万 token 的 BEAM-1M 上，RAW-RAG 摄入全部历史只要 **0.3 小时**，而最慢的 Memora 要 27 小时——差了 83 倍。

**一份505篇大模型论文合集，包含264篇前沿论文和241篇顶会论文**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=112a91e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwDrAV9sT6SJibnwjjpialH04nNrYn1XDVITnAFWeD3Amdic2vnbRibGqUdvvqPn1hmHSj1T9AYXY2Vm632zqlYEoCX3H9TvtcBEq0s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 动机：记忆突变其实极少发生

先审了一道基础题：记忆任务里到底有多少动态状态变更？

他们审计了 Mem0 在 LoCoMo 和 LongMemEval 上的全部写入决策：

* \*\*UPDATE + DELETE 只占 4.39% / 2.46%\*\*，真正生效的突变更是只有 1.90% / 1.34%
* 很多”更新”提案其实是重复内容或格式错误

![Mem0 写入决策分布与突变率](https://wechat2rss.bestblogs.dev/img-proxy/?k=911abee4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDvwE4G34ibWL8G48JEiboYGIdy8EAoSVeicroMdibMNdHlmAJW9PhVcf15aW91Fia1DG3tyRrFN6eibpKkiaibphsLicXpic3SVbNCQr3rE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Mem0 写入决策分布与突变率

接着做了一个更狠的对照实验：把 UPDATE 换成无脑追加（ADD）、DELETE 换成 NONE，LoCoMo 准确率不降反升，\*\*67.36% → 69.42%\*\*，每个子类都在涨。

![突变策略消融](https://wechat2rss.bestblogs.dev/img-proxy/?k=84f8cde3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCdXgtOeu76ibzY1Sn4Dt1oVoG7xAW5W7icTY3HUaviao0qw8RnTMp50IsKUxdMQTVrOACku3X6rJH9rgYdYibKO7icKktjfeku52LE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

突变策略消融

**启示**：既然显式维护状态收益甚微，那”强大的 Reader 直接从原始证据中推理状态”这条路就值得一试。

## 方法：RAW-RAG 到底有多朴素

RAW-RAG 的管道只有三步：

1. **切分**：对话按 256 token 窗口、32 token 重叠切块，不做任何 LLM 抽取或摘要
2. **检索**：余弦相似度召回 Top-128
3. **重排**：交叉编码器精排，取 Top-15 交给 Reader

![三类系统管道对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfcddf81&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAtP4XMz9Iop7gN9jtSaZY7Bp1SJEia1eWwoflow8nv7lUKT6FwTZnpT1OcoByeBJiakOIf28e52lcuGkosIzH5p3G69icKzB2nCI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

三类系统管道对比

没有记忆图谱，没有原子事实抽取，没有迭代检索——状态重建的全部工作都交给 Reader LLM 在读证据时完成。

对比图一目了然：EverMemOS 和 Memora 的 Build/Store/Recall 阶段各有复杂结构，而 RAW-RAG（图 c）就是一条直线。

## 主结果：六组设定拿第一

在 LoCoMo、LongMemEval、MEME、MemoryAgentBench 四个基准上，对比 12 个主流记忆系统（Mem0、MemOS、EverMemOS、MemMachine、Memora 等）：

![主结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e9c8ccc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBVIZeSQDWBItjwxlPXrpNUTkDhDmqic01KJv5YpziaNrIkNoOwWUxjA2l9hvF7jYSS0ib9icGRcwjWWUwGfVFqXIT0vNsblKHicntY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

主结果

* LoCoMo（GPT-4o-mini / 4.1-mini）：**89.07 / 93.70**，领先 0.65–0.95 分
* LongMemEval：**87.53**，领先 0.13 分
* MEME（GPT-4o-mini）：领先 2.24 分
* MemoryAgentBench：领先 4.48–5.53 分
* 唯一失手的是 MEME + DeepSeek-V4-Flash，被 MemMachine 反超 1.52 分

## 消融：加法全是负收益

在 MemoryAgentBench 上做了严格消融（2 万次 bootstrap + Holm 校正）：

![消融实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2231770&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDVB2LDsXhTOUQ5ibQVGgPpGyibh9XT0OKok9qT5wEAwoGjr0vEgRAc1CvdXp0AGEV1EeyibnrKAaRp1g1ezc90DyhMgMibasUbGP0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

消融实验

* **去掉重排序**：-3.92 分——重排是 RAW-RAG 的关键组件
* **只返回 1 条证据**：-11.73 分；k=5~60 都稳，k=120 反而掉 14.57 分
* **加原子事实抽取**：\*\*-19.62 分\*\*（测试时学习能力从 47.68 崩到 15.37）
* **加摘要、加图扩展检索**：分别 -5.81、-5.78 分

一句话：**所有”记忆管理”加法全部掉分**。摄入阶段的压缩和改写，丢的是后面检索救不回来的信息。

## 为什么朴素 RAG 够用？

论文最有价值的部分是机理分析，三个发现层层递进：

**发现 1：瓶颈在”证据覆盖”，不在”证据利用”。** RAW-RAG 的覆盖率最高（45.29% / 76.35%），各系统利用率差距却很小——系统之间的差异主要在”能不能把证据捞出来”。

**发现 2：原始历史保住了推理路径。** 光检索到”答案值”不够，还需要时序与依赖路径。RAW-RAG 的条件路径覆盖率 62.34%，而 MemU 只有 9.62%。

**发现 3：摄入时丢的信息，检索救不回来。** 给每个系统”完整记忆库 + 金标定位”的 Oracle 条件，保留原始内容的 RAW-RAG 和 MemMachine 恢复到 57.5%，最接近原始证据上界 61.6%；其余系统差距最高达 -30.5 分。

![完整存储恢复实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0b0e2b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCLYpxlrzyRfTWenToQ5tc8g8zQ3swuKmCJ4ia73mHBFXiap2K4wE50soBA3bOicJY0HDG7jiamHogetDt6ibvxNg0lcJOicTVl0Ku00%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

完整存储恢复实验

```
Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought  
arXiv:2610.30755  
代码：https://github.com/Litmeb/RAW-RAG
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=dbb61433&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512942%26idx%3D2%26sn%3D295a3e81ba8fc8b579d98bc59f6b4592)
