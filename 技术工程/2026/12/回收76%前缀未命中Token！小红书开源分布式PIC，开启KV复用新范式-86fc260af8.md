---
title: "回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式"
source: "小红书技术REDtech"
category: "技术工程"
score: 85
published: "2026-12-03T17:59:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4"
tags: ["Nebula", "位置无关缓存", "KV Cache"]
---

# 回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式

小红书联合上海交大、北大提出Nebula分布式位置无关缓存，论文显示中位TTFT降61.4%，回收76.1%前缀未命中token。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4)

## 内容

原创 REDtech 2026-12-03 17:59 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=80401ae6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FP9Hs04VFGRmIrrE7hEECeYXvc6omckEGNKDHQQMic0notUFZxRumO65RA0iaNZQEIsLJymxVj6iaxOetW3e4tdg348mQEiaaFmq8Rd3fgvlEsso%2F0%3Fwx_fmt%3Djpeg)

将位置无关缓存片段提升为分布式系统的第一公民。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4df6bf45&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FP9Hs04VFGRkcArVfSMfHLVbLwQRabf3NC55ZoleM896uQq19zYTyyR6jdqS30ZC3lnu0mgoGMw2TLic9eK9y9lMAVziaGKcfhfKNcbwdSw61Q%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**摘要**

随着 RAG（检索增强生成）和 Agent 成为大模型的重要应用形态，一条请求往往需要拼接检索文档、工具返回、记忆文件等多个文本片段。长上下文让 prefill（预填充）成为显著的计算开销，也让首 token 延迟（TTFT）成为交互体验的瓶颈。位置无关缓存（Position-Independent Caching，PIC）允许重复片段在不同前缀下复用，但现有 PIC 主要在单个 worker 内工作；分布式缓存系统虽然能跨节点共享 KV，却仍依赖严格的前缀匹配。**如何让 PIC 真正用上整个集群的缓存与算力？** 小红书联合上海交通大学、北京大学提出 **Nebula**，将 PIC 片段视为集群级缓存管理与计算调度的第一公民，实现跨 worker 的片段复用与冷片段并行 prefill。在 4 个模型、4 个真实 RAG 与 Agent 工作负载上，相比 Local-PIC + Dynamo，Nebula 将中位数 TTFT 平均降低**61.4%**；相比仅使用前缀缓存的 SGLang + Dynamo，回收了 **76.1%** 无法被前缀缓存命中的输入 token。

**论文标题：**

Nebula: Distributed Position-Independent Caching for LLM Serving

**论文链接：**

<https://arxiv.org/abs/2611.09474>

**代码链接：**

<https://github.com/redai-studio/Nebula>

**关键词：**

大模型推理，分布式缓存，位置无关缓存，KV Cache，Prefill 调度

**01**

**背景：片段能够复用，集群还没有用起来**

RAG 请求会把检索到的多篇文档插入 prompt，Agent 则不断把工具输出、环境观测、代码文件和记忆加入上下文。同一份内容可能被多次使用，却出现在不同位置、跟随不同前缀。

主流服务系统使用的**前缀缓存（Prefix Caching，PC）**要求从请求开头连续匹配：一旦前缀不同，后面的缓存即使对应相同文本，也无法直接复用。PIC 放开了这一约束，让应用指定的独立片段可以在不同前缀下复用，并通过必要的修正或重算控制偏差。

理论分析显示，RAG 工作负载是 PIC 的主要收益区，平均前缀缓存命中率仅为 12.4%，PIC 平均能回收**82.0%**的前缀未命中 token。在 Agent 工作负载 τ-bench-Retail 和 nebius-SWE-agent 上，即使前缀命中率已达 92.6% 和 95.3%，PIC 仍有机会分别回收剩余未命中 token 的 **55.1%**和 **47.0%**。工具返回、环境观测和跨 Agent 共享内容，都是前缀之外的重要复用来源。综合 6 个真实 RAG 与 Agent 工作负载，PIC 平均可回收**72.1%**的前缀缓存未命中 token，是新一代缓存优化范式的有力候选。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b216b7e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRmvN3RNvSjCfAibxso67mGO9lw2wCvqjictWAv4mjvJsB89G0OK3FUOJ9eSbia90MqVaZNXrIicbTNMibVZT7HZ3I08E7wicRCHjO5Fs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 1：分布式 PIC 可以同时复用远端片段，并让多个 worker 并行计算冷片段。*

但把支持 PIC 的 worker 接入现有分布式路由器，并不会自动获得这些收益。在 7 个 prefill worker 与 1 个 decode worker 的集群上，worker 本地 PIC 的缓存命中率仍比理想 PIC 上界低 **10.6–56.7 个百分点**，P99 TTFT 达 P50 的 **2.1–10.2 倍**。原因在于，路由器仍按前缀寻找缓存，无法定位其他 worker 上的 PIC 片段；调度器仍把请求看作一个整体，无法将可独立计算的冷片段分给空闲 worker。因此，**远端已有的片段被重复计算，空闲算力也无法帮助长请求尽快完成 prefill。**

**02**

**核心创新：围绕 PIC 片段统一管理集群资源**

Nebula 将 PIC 片段提升为可以独立索引、放置、传输、复用和计算的集群级对象，并围绕它组织缓存视图、容量管理与 prefill 调度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2fcde5c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRkLmxIA5pQYYV92koPwKKaAvSOxkvLqA2BX9D9Rz1G9ib2MnKbmF4TYlv9oXGdxrGqrA3No8oOibUXiaO7iaWZua1bGs7woCpkK21g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 2：控制面统一维护集群视图、管理缓存容量并生成执行计划，数据面负责缓存传输与模型执行。*

请求到来后，Nebula **先匹配前缀缓存，再对未被覆盖的 PIC 片段执行位置无关匹配。**命中的片段可从本地或远端获取，未命中的 PIC 片段可分发到多个 worker 独立 prefill；最终由一个 combine worker 汇集所需缓存，调用 PIC 后端完成组合、剩余内容计算和必要重算，再进入标准的 prefill–decode 分离流程。

应用通过 <pic>...</pic> 显式标记可独立复用的文本。未标记内容继续通过前缀缓存复用，或在完整请求上下文中计算。Nebula 通过统一接口接入不同的 PIC 算法后端（例如 CacheBlend、EPIC、A³ 和 HYPIC 等），由这些后端负责具体的缓存修正与质量权衡。

**2.1 集群视图：调度时立即记账，执行事件确认真实状态**

一个请求拆成多个 PIC 片段后，集群中需要追踪的对象显著增多。在统计的工作负载中，每条请求的片段数中位数为 11–106，P99 最高达到 413；各片段又可能处于排队、计算、入缓存或被淘汰等不同状态。

只根据调度决策推测缓存位置，视图可能偏离实际驻留状态，出现“目录显示命中，worker 却没有可用数据”的无效命中；如果完全等 worker 确认后再更新目录，后续请求又可能看不到已经在途的相同片段，从而触发重复 prefill。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=46b88411&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRlpcibJVswwIQsEMLZtTZiaah2Jfb4g6T0q8AI23I5K2L9MqTj5oibndQvpD48dWZ7O1Itg5NYyNPelvNeb1Q2M2YBPqEvbDP5OSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 3：路由器及时记录已派发的工作，worker 事件持续确认或修正缓存与负载状态。*

Nebula 将两种信息结合起来：**派发时立即记录预期缓存位置，并预留计算负载；执行中再由 worker 的缓存入库、淘汰和任务完成事件确认或修正记录。**后续请求可以识别并等待已经在途的片段，减少重复计算。

对于尚未确认的缓存位置，Nebula 设置有效期，超时后移除；已经确认的缓存位置则由真实淘汰事件维护。计算负载预留只有在任务完成或确定不再执行时才释放，避免把仍在排队的工作误判为空闲资源。

**2.2 缓存容量：用全局 ghost-hit 反馈调节 PC 与 PIC 的份额**

PC 和 PIC 需要共享有限的缓存空间，但不同负载对它们的需求并不相同。连续对话与 Agent 迭代往往能复用长前缀，RAG 文档则更常出现在不同前缀之后。统一按最近使用时间淘汰，可能让一种缓存挤占另一种；固定各占一半，又可能让一侧空间闲置、另一侧频繁淘汰。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a12b78b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmTZtXqCtsEMjT1HAjuSDwvtFwS9BWLkbNibShwq5mSA6JImYtjqf7gkWZwl9BWjqXjasJztLXJOKtDMGWxsURyY7ic0CCkl9ZeI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 4：保留已淘汰条目的标识，通过后续重访判断 PC 与 PIC 的容量需求。*

Nebula 借鉴 ARC 的反馈思路，在路由器维护两类缓存的驻留目录和 **ghost 历史**。ghost 历史只保存已离开集群的缓存条目标识，不保存 KV 数据；当后续请求再次访问这些条目时，就能发现“如果当时多留一些空间，本可以命中”的需求。

系统按重访涉及的 token 数比较两类需求：PC 的 ghost token 更多，就提高 PC 的目标份额；PIC 更多，则提高 PIC 的目标份额。这个比例是**软份额**：更新后改变下一次回收空间时的淘汰优先级，不会立刻搬动或清空缓存。这样既能让空闲容量被利用，也能逐步跟随工作负载的复用需求变化。

**2.3 Prefill 调度：共同考虑排队、计算与 KV 传输**

分布式 PIC 的调度需要同时回答三个问题：在哪里汇集缓存，冷片段交给谁计算，以及使用多少个 worker 并行。

一味追求缓存本地性，可能把计算集中到繁忙 worker；一味追求负载均衡，又可能产生大量 KV 传输。**更少的网络流量或更均匀的计算量，都不一定意味着更低的 TTFT。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ac83cad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRmtR7p0vCiaDpwS9VomhTXmZPBKibm85VqbeLOVBL05Hj8gPvK0n80TVgDPicjVCxqle8OBCLG4iaWDJ6eVSrmGtHVglmpcttPTfUA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 5：冷片段计算、缓存复用与控制消息可以重叠，所需 KV 就绪后执行 combine prefill。*

Nebula 用一个统一的完成时间模型评估执行计划：对每个 worker 估算排队、片段计算和 KV 传输的代价，取最慢路径，再加上 combine prefill 的开销。不同代价统一换算为等效 prefill token，传输系数通过离线 profiling 获得。

调度器枚举 combine worker，初始将冷片段留在该 worker 计算，再按片段长度从大到小尝试向其他 worker 分配。**只有当预测完成时间降低时，才接受这次分配。**因此，片段并行度与计算位置会随负载和缓存分布调整，并同时计入远端执行带来的传输成本。

**03**

**效果验证**

Nebula 基于**SGLang 与 Dynamo** 实现，通过 **NIXL** 传输缓存。评测使用两台各配备 4 张 H20-3e GPU 的服务器，部署为**7 个 prefill worker 加 1 个 decode worker，每个 worker 使用单张 GPU。**

四组配置覆盖不同模型、PIC 后端与应用场景：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3a46292&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRkUIPkXpkfSpLt1O90qQwH63qeq2FrdvnXsx9eG0lfMictyVVBfvmnSic2bPeXXgXnH1990wclh9MZ6SNoAKE62OcNyWdgzTHnOo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

端到端实验保持原请求顺序，以泊松到达过程测试不同请求速率，从冷缓存启动。

**3.1 中位数 TTFT 平均降低 61.4%，尾延迟同步下降**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6d7b074&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRkrGUbHnAP28ibgDBMfO8ZorQWswx8nwZmNCt8rQCFvss8D8QGcuVGTZicLzgn0vkgTSicrDuU8QBr1OTlJqukB034gzXZBriaw2Kc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 6：相比前缀缓存部署与 worker 本地 PIC，Nebula 在各测试请求速率下均取得更低的中位数 TTFT。*

在四组配置共 20 个实测设置上，相比**Local-PIC + Dynamo**，Nebula 将中位数 TTFT 平均降低**61.4%**；相比仅支持前缀缓存的**SGLang + Dynamo**，平均降低**76.7%**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=432b60b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRllWUg1UErEk57SG3WuD9NINcYvumoPexPVZGHyiajtzoLBhooZolic1IkeRt3Ry5OtmfIArUy9J2pDsLboPBV6AZGR07dSVatMU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 7：四个工作负载的 TTFT 累积分布。Nebula 相比两种基线均降低 P99 尾延迟。*

在分别为 6、6、30、8 QPS 的尾延迟测试中，Nebula 相比 Local-PIC + Dynamo 将上述四个工作负载的 **P99 TTFT 分别降低 93.5%、76.1%、97.3% 和 90.9%。**

**3.2 平均回收前缀缓存未命中 token 的 76.1%**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=288cdd25&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRnwUIV1pjCyhk2WU7giasVl2uIUicicnnyIVzRazfuPuGTv6MT6I2qEXIDdVePqib0viaxHSdg1XF0ib9hibSrAhergbFubk5LcHtia7dc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 8：跨 worker 的 PIC 复用提高缓存命中率，减少重复 prefill。*

以 SGLang + Dynamo 的前缀缓存为基线，Nebula 在 ChatRAG、RAGPulse、τ-bench-Retail 和 ChatDev 上，分别回收了原本未命中 token 的 **84.7%、42.1%、86.3% 和 91.2%**，平均为 **76.1%**。这里的“回收率”以原先前缀未命中的 token 为分母。

在各工作负载的最高测试请求速率下，Nebula 的总缓存命中率分别达到**84.82%、58.99%、93.67% 和 93.17%**，比 Local-PIC + Dynamo 高出 19.48–67.23 个百分点。

**3.3 更多请求能在 1 秒首 token 时限内完成**

在 ChatRAG 的 12 QPS 测试中，以 **TTFT 不超过 1 秒**为条件，Nebula 的有效吞吐达到**11.66 请求/秒**，Local-PIC + Dynamo 为 **1.68 请求/秒**。

组件实验进一步验证了三个机制的作用：

* **视图同步：** 在 40 QPS 下，相比只做乐观记账，Nebula 在 RAGPulse 与 τ-bench-Retail 上的无效命中 token 分别减少 98.4% 和 100%；相比只依赖执行事件，重复计算 token 分别减少 96.1% 和 95.1%。
* **容量管理：** 在 ChatDev 的 12 QPS 测试中，自适应分配相比统一 LRU 与固定各半分区，将中位数 TTFT 分别降低 20.8% 和 23.4%。
* **Prefill 调度：** 在 τ-bench-Retail 的 40 QPS 测试中，联合考虑计算与传输，相比优先本地性的策略和优先负载均衡的策略，将中位数 TTFT 分别降低 48.9% 和 19.8%。

**04**

**总结与展望**

Nebula 围绕 PIC 片段打通了集群级缓存复用与计算调度：**通过及时且准确的视图追踪在途工作与真实缓存，用全局 ghost-hit 反馈调节 PC/PIC 容量，再根据排队、计算与传输代价选择 prefill 执行计划。** 已经算过的片段可以跨 worker 复用，尚未缓存的片段可以利用空闲算力并行计算。

在 RAG 与 Agent 上下文持续增长的背景下，Nebula 为多种 PIC 算法提供了统一的分布式执行框架，让片段复用从单个 worker 扩展到整个集群，为长上下文推理服务降低延迟、减少重复计算提供了系统支持。

.

**团队介绍**

**我们是小红书大模型基建部（RAI Studio），负责公司级 AI 大模型全链路基础设施建设（Github主页<https://github.com/redai-infra）。>**团队完整闭环「算力 - 框架 - 平台」，致力于解决产业级大模型生产效率问题，构建了 Relax RL训练框架、RedSlim 压缩工具、rLLM 推理框架、QuickSilver、Red Token Hub、AgentSphere等覆盖大模型生产、服务、应用场景的公司级平台产品，重点探索方向包括长文多图千卡 RL 训练、Agentic 场景高效推理、Efficient LLM 加速算法、万卡集群异构算力调度、AI Native 大模型平台能力等。

**我们致力于打造小红书面向 AI 时代的生产力底座**，在训练、推理、压缩、MaaS、算力和 Agent 等方向持续建设领先、可靠、易用的 AI Infra 能力，让模型能力像水电一样稳定、普惠、低成本地服务社区、大商业、国际化、审核、企业智能等核心业务场景，并推动小红书在大模型 Infra 领域形成清晰的行业辨识度与长期技术影响力。

.

**招聘信息**

**2027届校招岗位：**

* 大模型训练框架研发工程师：小红书招聘
* 大模型推理加速研发工程师：小红书招聘
* Agent平台全栈研发工程师：小红书招聘
* 大模型MaaS架构研发工程师：小红书招聘
* 大模型平台全栈研发工程师：小红书招聘
* 大模型算力平台研发工程师：小红书招聘

**顶尖人才计划岗位：**

* 【REDstar】大模型 Infra 工程师：小红书招聘
* 【REDstar】AI Agent Infra 工程师：小红书招聘
* 【Ace顶尖实习生】全模态Agent长程任务RL算法+工程Co-Design研究：小红书招聘
* 【Ace顶尖实习生】全模态大模型理解与生成轻量化及加速算法研究：小红书招聘

**欢迎关注大模型基建部小红书账号，我们将在上边分享更多 AI 基建技术探索与招聘信息～**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da699c56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRlC7bM9Vribun8GEakXwgDDJliccatJqibFCMOJzFkcDeDcPtyTgZeKwp6OWmA11IYlfK7bPziajPhBA3nAibnI5g36fsRYAw0SwU54%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68990109&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRncicwySTVR0l6bVMrxic5WKicjZfwicCP65y41Tm3fA0AQ2MiaWJicr9LAJyNCM9N54IyqtFX1TwHTdlZ2ZI7JnduhhJnrBJItyTxU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1f0059b0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4OTc2MzczNg%3D%3D%26mid%3D2247497296%26idx%3D1%26sn%3D9eadfba445533f35e3156b215bbdc2f4)
