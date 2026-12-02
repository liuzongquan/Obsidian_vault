---
title: "刚刚，DeepSeek开源！国产芯片扛起AI推理"
source: "机器之心"
category: "人工智能"
score: 86
published: "2026-12-01T23:28:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651077466&idx=1&sn=64b030e7cc4b7fddb26fc361f5f2b81d"
tags: ["DeepInfer", "昇腾950", "国产算力推理"]
---

# 刚刚，DeepSeek开源！国产芯片扛起AI推理

DeepSeek开源DeepInfer在华为昇腾平台的推理代码，实测首字时延277ms、单流137.9 Tokens/s。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651077466&idx=1&sn=64b030e7cc4b7fddb26fc361f5f2b81d)

## 内容

机器之心 2026-12-01 23:28 四川

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e24c6365&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5L8bhP5dIqEd04s6qp6z456LKcYoSrhaKFTXajypm9eegMicgBhYFFBEr6wWEUPSfKolR9amMazsQFlOhpia0Zmpnw21uKKE3LllxlNmiajP60%2F0%3Fwx_fmt%3Djpeg)

刚刚，DeepSeek 正式开源高性能推理框架 DeepInfer 在华为昇腾平台上的全套生产级推理代码（采用 Apache 2.0 协议）。

该方案已在真实业务中承接 DeepSeek-V4.1-Flash 的大规模用户流量，标志着新一代国产算力按高标准提供大模型线上推理服务的能力通过实战验证。

官方披露的 12 月 1 日 16:00—18:00 线上实测数据显示，在华为昇腾 950DT-PC16 UBL128 机型上（P:D 卡比 1.24:1），面对平均 98.44K Tokens 的超长输入与 97.20% 的缓存命中率，模型 P50/P90 首字时延（TTFT）分别为 277ms 和 459ms，单流输出速度达 137.9 Tokens/s（Decode 每卡吞吐 7.409K tps，Prefill 含缓存满载吞吐 929.6K tps），且 KV Cache 不活跃保存时长超 72 小时。

按闲时价格及 Prefill 80% 负载测算，单卡每小时收入达 117.9 元（约 17.6 美元），兼顾低时延体验与商业回报。

据 GitHub 官方仓库信息，DeepInfer 基于 vLLM 等项目深度演进，原生支持 NVIDIA SM100 GPU 与华为昇腾 950 NPU。针对昇腾 950DT，团队重点优化了融合注意力、Mega Gate、FP8 einsum 输出及原生 DeepSelect 等核心算子，引入 UDMA 加速专家并行负载均衡（EPLB）并以大页内存优化 KV Cache 分配，同时支持 DSpark 投机解码、SWA 有界重放、异步调度、批次不变推理、确定性采样及结构化输出等特性。

仓库同时说明，本次开源涵盖离线推理与规模化服务的核心引擎能力，并配套开源了多协议 API 编解码组件 deepseek-recipe 与详尽的部署架构 Q&A；分布式 KV Cache 存储与全局负载均衡因耦合内部基建暂未开源。

DeepSeek 表示，未来新模型的推理代码与性能优化将持续在 DeepInfer 开源，进一步加速国产算力生态落地与技术普惠。

开源地址：https://github.com/deepseek-ai/DeepInfer

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7f013204&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MzI4MjgzMw%3D%3D%26mid%3D2651077466%26idx%3D1%26sn%3D64b030e7cc4b7fddb26fc361f5f2b81d)
