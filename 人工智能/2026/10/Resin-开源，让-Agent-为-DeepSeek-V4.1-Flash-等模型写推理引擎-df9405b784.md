---
title: "Resin 开源，让 Agent 为 DeepSeek-V4.1-Flash 等模型写推理引擎"
source: "AINLP"
category: "人工智能"
score: 82
published: "2026-10-26T20:35:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455831&idx=1&sn=ed1e895d6beb02d5f1e1a9154525bd2e"
tags: ["Resin", "推理引擎", "Agent生成内核"]
---

# Resin 开源，让 Agent 为 DeepSeek-V4.1-Flash 等模型写推理引擎

Eric Zhang 开源 Resin，让 Agent 为指定模型和硬件写前向与计算内核，已支持 DeepSeek-V4.1-Flash，性能与 DeepInfer 差 5%-10%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455831&idx=1&sn=ed1e895d6beb02d5f1e1a9154525bd2e)

## 内容

原创 NLPer 2026-10-26 20:35 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79934915&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvlvFcnSB68FDUI5jpNoQJB7RQBYx5jtibjKzJgszy8FWI7k4GcYFResEiaT9o23uMhBW7KA3vOzDOqDLEn3AiaTiaThic5Jo9ujjWp4%2F0%3Fwx_fmt%3Djpeg)

推理引擎也能这样写

Eric Zhang 开源了一个叫 Resin 的项目，让 Agent 为 DeepSeek-V4.1-Flash 等模型编写推理引擎：调度、缓存和服务接口复用现成底层，Agent 专注于指定模型和硬件的前向传播与计算内核。

它已经支持最新的 **DeepSeek-V4.1-Flash-1017**。Eric 在发布帖中称，Resin 跑 DeepSeek-V4.1-Flash 的性能与 DeepSeek 自研引擎 DeepInfer 相差约 5%—10%，同时具备 HTTP 服务、指标和前缀缓存。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c409703d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmmPvKepVn2AhxvMdZVcbHG1Nb6Aibbr032ZibfLRhIcwaH0W0ou392ubeGphPbkHpYVveHq0a3OxnXZUPjSvFI6OZ2o1VYjAKOE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Eric 放出了一张图，对比了 Resin 前后两个版本与 DeepInfer 的解码表现。

![DeepSeek-V4.1-Flash 在 128K 上下文下的解码表现](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa95ec28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvnQicz9tn21KXAngzUafz7kInZhNFd0I4Qgkbl4163qxp0icSCelhPfg5KGlibIk17t71IdxXibUbCziczfRhq3JBib1TOvjx7kiaqCCk%2F640%3Ffrom%3Dappmsg)

DeepSeek-V4.1-Flash 在 128K 上下文下的解码表现

Resin 使用 8 张 B300、EP8，处理 128K 上下文，其中约 124K 是共享前缀、4K 是私有部分。左图横轴是单个用户的生成速度，纵轴是每张 GPU 的总吞吐。蓝色是更新后的 Resin，灰色是旧版，橙色是从 DeepInfer 公布结果中近似取出的曲线。

## 不必重造整个引擎

Eric 认为，过去让 AI 写推理引擎不太可靠，一个原因是每次都从零开始，把调度和服务层那些难处理的事情重做一遍。

模型能生成 token 之后，服务端还有许多事：请求怎样排队、怎样组成批次、KV Cache 怎样分配，多个请求的相同前缀怎样复用。换一个模型，这些工作仍然要做。

Resin 用 Rust 写了共享的 Engine，负责请求调度、缓存与运行状态。模型侧的 Runner 则负责权重、前向传播和计算内核。

两者通过一份固定的批次计划衔接。Engine 准备好这一轮的 token 和缓存位置，Runner 执行计算、返回结果，再由 Engine 更新进度、回收结束请求的资源，安排下一轮。

这样，Agent 可以集中解决一个明确的任务：**让这个模型在这组硬件上算得正确、跑得更快。**

Woosuk Kwon 随后引用了 Eric 的帖子。他说，vLLM 也在往同一个方向走，已经投入了很多工作来隔离模型专属代码，而且效果很好；团队还在考虑把更多组件迁到 Rust，Resin 为这个方向提供了一个有说服力的例子。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16cbbeba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvlsMLdgowuKPgsicAfAgJqnKIJdHFUYYWg2ywkW1VsKuwqvxWIVR3xiauHAw5gA65LlyIIpuhWawoy9eYw65hibVA65pm316Lu0XE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 换一个模型继续做

DeepSeek 之外，Eric 还试了 GLM-5.3-Flash。他写好模型接入 Skill，让 Codex 连夜工作，得到一个带 MTP 的推理引擎。按他的说法，B200、EP4 配置下最高达到每秒 6 万输入 token、1.6 万输出 token。

![GLM-5.3-Flash 在 4 张 B200 上的吞吐与交互速度](https://wechat2rss.bestblogs.dev/img-proxy/?k=924b2ca3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvmOr8BgrnrVuxfu3aG0dHvmxLNMRU1cZntNrFlUD1HsbntMUxuRPlSWvEhia8ss4MicB1phPQziaaS6WA4h09J6fom1Gb8ZFmnL2U%2F640%3Ffrom%3Dappmsg)

GLM-5.3-Flash 在 4 张 B200 上的吞吐与交互速度

这张图使用 4 张 B200、NVFP4 和 8K 上下文，比较 EP4、TP4 以及 MTP 的影响。纵轴按单卡统计吞吐，Eric 报出的约 1.6 万输出 token/s 则是四卡量级。

这次过夜实验之前，Eric 已经做了一个月的底层开发，最近一周又受 DeepInfer 启发，补上不少功能和并行能力。他在后续帖中也提到，DeepSeek 和 GLM 都很复杂，前面几天一直在处理 bug、非法内存访问、崩溃和出问题的内核。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f34ee8f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmJNacftic4k4G2l2PhIJLrQovHicl20DLicAxG3Uib0q6c3tEODgzNccGrjS205RKFGBlwicOlvUxJ2K0Sq1HdMQwibjH2wxicTnZyUA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

项目里的 Skill 把这类工作排出了可执行的顺序：先确定权重、精度、硬件和运行范围，再用参考实现对比 logits 与生成 token。正确性过关后，才进入 CUDA Graph、推测解码和内核优化。

例如，推测解码的草稿可能全部接受、部分接受，也可能全部拒绝。Agent 需要检查这些情况下的模型状态与缓存回滚，随后再通过 HTTP 服务测试并发和前缀复用。优化记录可以保存为原始 JSONL 和 Perfetto trace，下一轮继续沿着实际瓶颈改。

Resin 目前仍是实验项目，想研究新模型或新硬件实现，可以从仓库的 `add-resin-model` 和 `optimize-resin-performance` 两份 Skill 入手，也可以把 Resin 作为库导入，保留自己的模型代码。

项目地址：<https://github.com/ekzhang/resin>

## 参考链接

* Eric Zhang 发布帖：<https://x.com/ekzhang1/status/2114516258188153215>
* Woosuk Kwon 引用帖：<https://x.com/woosuk_k/status/2114543216854991156>
* Eric Zhang 开发补充：<https://x.com/ekzhang1/status/2114567676681142474>
* Resin 项目与文档：<https://github.com/ekzhang/resin>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=470044a5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650455831%26idx%3D1%26sn%3Ded1e895d6beb02d5f1e1a9154525bd2e)
