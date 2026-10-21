---
title: "DeepSeek杀疯了，刚刚把家底都开源了"
source: "PaperAgent"
category: "综合"
score: 86
published: "2026-10-20T18:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=1&sn=7a7ad3dd8522df7853662a7ba1087e8e"
tags: ["DeepInfer", "推理框架", "155万亿Tokens"]
---

# DeepSeek杀疯了，刚刚把家底都开源了

DeepSeek开源线上推理框架DeepInfer与deepseek-recipe，公布单集群155万亿token/天等实测数据。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=1&sn=7a7ad3dd8522df7853662a7ba1087e8e)

## 内容

PaperAgent 2026-10-20 18:13 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a23e3b0b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCmib3jlHBiauV4NoBEib3ibSPSJ2UicpQsLoquwxPx5iaTIXIcibGb2UMYxEg4ic9bblc45R1XVjb1rL952n5HClSjiaRNOcMEeS0zMibV8%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

就在刚刚，**DeepSeek**官方发文，正式开源大规模云服务推理框架 **DeepInfer**，以及生产级 Token 编解码组件 **deepseek-recipe**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f3cabb8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAjmS0oS7vBExcazVKq1lZ7uQjsx4UduwH1aLStWDViaXiaYhZJsdicjwtF0YwY4cGJHGeKXyAK8wC5UgtDHwTicQbdjwANKHuDicps%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这不是又丢一个模型权重，而是把支撑 DeepSeek V4.1 Flash **线上服务的整套推理**家底摊开给你看：怎么部署、怎么调度、怎么省钱，全写了。

这次的诚意：

* 框架支持**英伟达 + 华为昇腾**双平台；
* **未来新模型**的推理代码和性能优化，都会在 DeepInfer 持续开源；
* 官方直接公布了**线上真实**的吞吐、延迟、命中率和收入数据。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9283c6cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBNWIVawv3qxCFrhwCwoZjbFtxicPIe0UtsM93E0CxsIa8JR4GCBzrdWOCrEtpictaHGoRoYyA1pefBscq5niczzpNfJCYxPpfibLA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 先看账本：155 万亿 Tokens/天，每卡每小时 38 美金

最能说明问题的永远是数字。官方晒出的线上实测：

![线上实测数据](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a5eee8d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDTFICeADfhBbCX2EY2TVUNic54ibdDdBj5phmDGs9ricsyYNV2Prfcib5XicNYnW6D2BPUvVrHgDeJOO9t0bJaxkO5KLmLmAib1WMFg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

线上实测数据

几个关键数字，感受一下量级：

* **Prefill**：不含缓存命中每卡 60K tps，算上缓存命中后每卡 **1.5M tps**；平均输入长度 77K tokens，输入缓存命中率 \*\*96%\*\*；TTFT 平均 400ms，P99 仅 1000ms。
* **Decode**：每卡 14K tps，吐字速度 230 tps（代码场景 300 tps）。
* **KVCache**：不活跃后仍保留 **72 小时**。

更狠的是经营数据：**单一集群吞吐 155 万亿 Tokens/天，整体收入平均每卡每小时 38 美金（按谷价）**，实际部署 P:D 接近 1:1。

这套账本是 DeepSeek API 敢打价格战的底气所在。

模型、RAG、Memory、Agent、Workflow、MCP、Human Gate、Evaluation 和 Trace 技术最佳AI应用开发实践

![](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=1&sn=7a7ad3dd8522df7853662a7ba1087e8e)

## 整体架构：PD 分离 + Wide-EP，四件套负载均衡

![推理系统整体架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=c384fdc6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDB83phhEy6FHNIPfJ47EfFiaYwmh66fOqJMsWibD16jiax8zYHEroUgdfiakgNHNrx7YAWlXojpJjA1GtEicgXFE1l4bUvOpsK8jHg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

推理系统整体架构

系统的优化目标很朴素：更大的吞吐、更低的延迟。打法是三板斧：

1. **节点内专家并行（EP）**：增大 batch size，提高矩阵乘效率；
2. **Vision Encoder / Prefill / Decode 分离部署**：分别优化 TTFT 和 TBT；
3. **并行策略按阶段定制**：

* Prefill：EP2~8，用常见的 8 卡机器，显存够用就用尽量小的 EP/DP；
* Decode：EP64~128 的 Wide-EP，跑 64~128 卡超节点，卡够就尽量开大；
* Vision Encoder：单卡即可，用最便宜的卡。

并行切大了，负载均衡就是生死线。DeepSeek 为此做了**四个负载均衡器**：Prefill / Decode / Vision Encoder / Expert-Parallel。以 Prefill 为例，实现分四层：按输入长度分桶（<16K / 16-64K / 64-256K / ≥256K）、DP 组间按剩余算力拉取、组内发给负载最低的 rank、单卡内用拟合的二次代价模型 cost(q, c) 反解 chunk size。

EP 均衡则靠**冗余专家 + 动态重排**：Prefill 每卡多备 4 个冗余专家，实测负载不均度（最慢 rank / 均值）压到 1.03~1.06；Decode 每卡 1 个冗余专家，实测 1.09。相当漂亮的数字。

## 离线基准：P 和 D 各自的性能曲线

光有线上数据还不够，官方还给了离线基准，方便社区复现对标。

**Prefill 侧**（EP4DP4、384+32 专家、131K 上下文）：

![Prefill离线基准](https://wechat2rss.bestblogs.dev/img-proxy/?k=f55a3329&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA1JqpK4tgF9cDn2KslUNe3NmqoSrNCaLqqtRfL7gALK83oZg4XmlWCiagWQ3WbsLDKDns4vqBMuicdfbMpZmyUy62v60br2oVpE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Prefill离线基准

batch 拉到 16K tokens/rank 后，每卡吞吐就站上 **85K tps** 以上的平台期，且延迟控制在 200ms/step 量级。

**Decode 侧**（EP64DP64、投机解码 per-token 接受率 75%）：

![Decode离线基准](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9db0535&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBYibNsiaRIIEBicj3LSDMiaIFwS2JJ0rwGg0EtCJtbYGxkHNn64DummwTEibZibossBeS1tJ4cVKnBLsYicpibxgysVWfn1XrDouvFgL8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Decode离线基准

曲线揭示了经典的吞吐-体验权衡：每用户 100 tps 时单卡吞吐可达 **26K tps**；要保证 300+ tps 的极速体验，吞吐就降到 10K 以下。线上取的 230 tps 正是这条曲线上的甜点。

## 三个最硬核的技术点

### 1. KVCache 分层存储：100 PiB 的记忆仓库

这是全文信息密度最高的部分。V4.1 的 KVCache 分两类：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9da20671&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCGHF57oMu7uoE4JDPaibcfY1QVYCLgFZv9jDu9TE7xK2qgafibxaE4zsNg9fbAysne7iarE20QB70yud5qDZLtM8ZMtm6OoRIPV4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* **3FS 集群提供约 100 PiB SSD 容量**，峰值聚合读带宽 **10 TiB/s**、写带宽 850 GiB/s，按 112 KiB 的 block 粒度做了随机读写优化；
* agent 流量 KVCache 留 3 天，chatbot 留 7 天；
* 命中路径三段式：匹配（关键路径）→ 取 KV（异步搬进 shm）→ 换入（GDR 直传 HBM，与前向计算重叠，不占 SM）。

### 2. SWA Bounded Replay：只重算 128 个 token

V4 时代 SWA KVCache 落盘占了近一半容量，却只在分钟级窗口内被复用，极不划算。V4.1 的做法：**不落盘，缺了就只重算最近 128 个 token**，注意力窗口截断在重算段内，代价变成与上下文长度无关的常数。Decoder 侧同样只重算 prompt 末尾 128 个 token，**总 prefill 计算量近乎减半**。线上 SWA KVCache TTL 约 180 秒，命中率 98% 以上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ddea9356&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwDjlfS11JXw8icH884nOIQicWS0nVKXeMes9fHcrxEvngJWap0zKia8GFOGb7GZHt9iaYGnYAbmkkyglAhrqnwVWHseNCdlowBzNl8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 3. DSpark 变长验证 + 零开销调度

* **DSpark 投机解码**：用 Confidence Head 预测每个 draft token 的接受率，把验证算力分给边际收益最高的 token，比固定验证 5 个 token \*\*吞吐再提 6%\*\*；
* **Asynchronous Scheduling**：CPU 调度和 GPU 前向完全流水重叠，GPU 全程无空转；
* 配套开源的 **deepseek-recipe**（Rust 实现）统一适配 Chat Completions / Responses / Messages 三种 API 协议，还解决了 special token 注入安全和超长文本 tokenize 加速的问题。

## 最后

值得注意：KVCache 管理和负载均衡组件因与内部基础设施耦合太深，**代码暂未完整开源**，但这次把设计细节几乎和盘托出。

![https://dl.acm.org/doi/pdf/10.1145/3789240.3829159](https://wechat2rss.bestblogs.dev/img-proxy/?k=44f89bd8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDaYg8QekxEC8Wiak0yzOt9mnbgqNzeQAMLqoZSQ08TAF411m88Isd4en2BQDTv7NdomYHtCDR1SeonY9lpzX72qqia0xlecCDgk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

<https://dl.acm.org/doi/pdf/10.1145/3789240.3829159>

家底都亮出来了，接下来就看社区能接得住多少了。

```
DeepInfer: https://github.com/deepseek-ai/DeepInfer  
deepseek-recipe: https://github.com/deepseek-ai/deepseek-recipe  
https://zhuanlan.zhihu.com/p/2095560295930508953
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fef0d7ae&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512831%26idx%3D1%26sn%3D7a7ad3dd8522df7853662a7ba1087e8e)
