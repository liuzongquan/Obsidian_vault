---
title: "Anthropic新作：AI科研最大的瓶颈找到了"
source: "PaperAgent"
category: "人工智能"
score: 82
published: "2026-10-28T23:25:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513064&idx=1&sn=0a46a89968f8e8263755ec204a79da09"
tags: ["Agent4Sci", "Claude Opus", "AI科研瓶颈"]
---

# Anthropic新作：AI科研最大的瓶颈找到了

解读Anthropic新论文：Claude Opus等Agent在20个科学基准上平均相对提升10.4%，但提升主要来自调参与数据增强而非真实科研创新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513064&idx=1&sn=0a46a89968f8e8263755ec204a79da09)

## 内容

PaperAgent 2026-10-28 23:25 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb149dfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBSdibgRsTRpQXIt6htotJz7qfPTje7knnBgPs6AqprLCTnluQGZ0tnaBH7x6K5A1HNSMnzz6pPazcDBzNHf2v97tkNKfs83sJ0%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

如果Agents已经在**20个科学基准**上全面超越人类发表的最优成果，是不是意味着**AI科学家**要来了？重塑Agentic框架：最新前沿综述

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2cb97fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAVHarMoEAVwHia5rAwRuI0pEicuF7lV4rPbzxexhyu51xtAI9Wib9YYrCLwbSkYhic617QC1yK6zzyIjnGY0LSibnLQhVloBfNWZ1w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic这篇新论文给了个反转：他们让最强的编码 Agent（ Claude Opus，Codex，Gemini） 去做科研，**分数确实全线飘红，可拆开操作日志一看，提升几乎全来自调参、换骨干、加数据增强**——分数是真的，科研却没那么真。

![Agent做科研技术架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=b308bf5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDn8YpULobCT914JJCtRyUSyhBnCmH2oMgGdMpatORSWicLDU28N8e1JfoW1oGE7mFHib8fpQxv3UxEYJPAgd9yOCcMr82P8Cku4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Agent做科研技术架构

更关键的是，Anthropic第一次AI 为什么还不会做科研拆成了三个可命名、可测量的**病灶**，以及**解法**。

## 先把事实立住：AI刷分确实已经很强

研究团队搭了 **Agent4Sci** 测试床：给 agent 论文、代码、数据和一个目标指标，让它从已发表的 SOTA 出发，在 **8 张 H200、12 小时、全程无人干预**的条件下把指标刷高。

![Figure 5：NeurIPS 2025 基准数据筛选漏斗](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4370aa4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBt3H7NJnaF7vjtreMI8uxHGibzRriakiaO38rN4es1WLSLlWdSictxdxeKYw3IMeKLSfG6RjicjY2fYpicJp49yibRn0s47P5BwqfPss%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 5：NeurIPS 2025 基准数据筛选漏斗

结果超出很多人预期：

* **每个基准都被超越**——20 个基准、25 个任务、11 个科学领域，无一例外；
* Claude Opus 平均相对提升 \*\*10.4%\*\*，Sonnet 9.6%、Gemini 6.8%、Codex 4.4%。

![Figure 1：科学爬山任务设定，与四大 agent 的平均相对提升](https://wechat2rss.bestblogs.dev/img-proxy/?k=728a6040&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD3J4rhxgu0BEkxX0Eq7MmicUqhIMB0bOLwQV7v8HTJ1qPrgRc24YQHXj5fqh8cF6oUwLq7sVU7ShDaAicMZZcmUjLicJ8BsYPpjk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 1：科学爬山任务设定，与四大 agent 的平均相对提升

而且这个分数是**干净的**：作者专门把”爬山 / 打分 / 审计”拆成三个隔离角色，爬山 agent 碰不到测试集，由独立 agent 跑分、再有个 agent 专查作弊，所以不存在测试集污染、指标操纵这类水分。

换句话说：**如果只看结果，AI 做科研似乎已经赢了。** 但论文真正值钱的部分，在下面。

## 拆开过程，瓶颈现形：这是工程，不是科研

Anthropic没有停留在分数，而是把数千条操作轨迹归类成七类策略——超参调整、模型架构、训练调度、特征工程、数据增强、损失设计、模型集成，画成了词云和频率分布：

![Figure 3：25 个任务上的爬山方法词云与频率分布](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea33519b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDGxtJE4ANj47o1sicV6eNwJthWt2cBbvVQib6lictoGSox5ycgZ4Rw0D06w9F18vCwyJIH2lxJt82ub7URzt1VMFanfyV5E8r1FE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 3：25 个任务上的爬山方法词云与频率分布

高频词几乎是一份**标准 ML 工程清单**：学习率调度、加深加宽、换骨干、权重衰减、数据增强……三家还有各自的”口味”：Opus 沉迷 cosine 学习率和大模型，Codex 偏爱池化和数据增强，Gemini 热衷特征工程。而真正”因题制宜”的问题特异性创新，**在三者中都极为罕见**。

连”怎么做实验”都还没定型：Opus 全程盯日志、迭代修正，Codex 提交一个长脚本就干等，Gemini 在两种模式间摇摆。

![Figure 4：单次运行的活跃时长、轮次与工具调用](https://wechat2rss.bestblogs.dev/img-proxy/?k=29308e13&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAJSZfuCWfHAC6RF2lXiaYZyoQVJdrdCaKtjNvfaQBMjTzLQeuu5Ooug9sveDeSQdPibYIYsJgzPrNUkXg9iaSrPrRib1Tiaxudpicuw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 4：单次运行的活跃时长、轮次与工具调用

一句话：**这是 auto-engineering，不是 auto-research。**

## 瓶颈到底是什么？三种研究病&解法

| 病灶 | 表现 | 对应**Skill技能** |
| --- | --- | --- |
| **新颖性误判** | 把 cosine 学习率这种老掉牙的技巧当成"创造性突破" | 研究构思（"疯狂科学家"人设 + 文献挖掘） |
| **资源浪费** | GPU 频繁空转、把可并行的实验串行跑 | 实验管理（实时监控 + 资源优先级） |
| **探索坍缩** | 一旦尝到甜头，就钻进局部扫参和堆集成 | 定时自检清单（每小时反问"这是在创新还是调参？"） |

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85f89f18&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA7EgicSNnxicmAicvd8N0klNicjG9wq0veTiaSg0nj3PlTmFSsQjLlz0JibWN9zvbZR8iaKcibpqWB1mOGXCqeiayflA4F0ZuH2xRuS3HQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

效果立竿见影

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7b90e774&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAjZ88l6PUVUmibHAE9QrxXCuwic6uX6rqiaN0j0ibDBCiaaQ5LgIIXcdwBDicqDfhfFxUoqyohrficwcNwpGY2CX8LQooBKevoT1KWjU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**Opus 平均提升从 10.4**% 直接翻倍到 **20.1**%，Codex 从 4.4% 到 8.1%。

最惊艳的是 **PFDelta**：提升冲到 **91%**。被逼着”像研究员一样思考”后，agent 意识到评估指标 PBL 可由基尔霍夫定律自监督推导、根本不需要标签，于是**把训练目标从 MSE 监督重构为以 PBL 为主损失**；推理时再把 GNN 预测当作交流潮流方程的”热启动”，迭代求精电压变量、把物理残差压到接近零。这一步已经是**物理感知推理**，而不是调参了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a33ab647&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBw47jzdHMju3tVlxswicBgSSsflWibCNicWSOHwnOPzQ2khjyAPLbRIEUHgBxgU16Ojc4xcrTjiaG5v1ADrJj82BkD2nVIQicic5libI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## AI 科研缺的不是更大的模型

AI 科研的瓶颈，**不在算力、不在参数，而在研究品味与方法论**；

**给 agent 配上研究流程的提示与脚手架，往往比干等下一代模型更立竿见影**。下一代 AI 科研该卷的，不是把分刷多高，而是提升里有多少真正的科学洞察。

```
https://arxiv.org/pdf/2610.28763  
Automating ML for Science:Can Frontier Agents Climb Scientific Hills in the Wild?  
https://github.com/maszhongming/agent4sci
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2498cdaf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513064%26idx%3D1%26sn%3D0a46a89968f8e8263755ec204a79da09)
