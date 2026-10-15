---
title: "DIRECT: When and Where Should You Allocate Test-Time Compute in Embodied Planners?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.12402"
tags: ["DIRECT", "测试时计算", "具身规划"]
---

# DIRECT: When and Where Should You Allocate Test-Time Compute in Embodied Planners?

论文提出DIRECT路由框架，根据多模态场景上下文为每个子任务分配测试时计算，在成功率不降下将平均延迟降低最高65%。

[阅读原文](https://arxiv.org/abs/2606.12402)

## 内容

arXiv:2606.12402v2 Announce Type: replace-cross
Abstract: Vision-Language Models (VLMs) are increasingly deployed as high-level planners for embodied agents, with an emerging strategy of scaling test-time compute to improve capability. However, we observe that doing so increases latency, token usage, and FLOPs while yielding uneven, often diminishing gains in downstream success, limiting where embodied agents can be deployed. We argue that choosing when and where to spend test-time compute is central to bringing frontier performance to the real world, and we can budget inference at the planning level. We introduce DIRECT, a routing framework that uses multimodal scene context to allocate compute at each step of a closed-loop agent, selecting a planner for every subtask, improving the success--cost Pareto frontier over fixed model selection. Across three dominant scaling axes, namely chain-of-thought depth, model size, and memory history, our experiments on VLABench and RoboMME show that test-time compute is not a uniform lever: different axes yield qualitatively distinct capability gains. We validate these insights on a physical Franka arm in a DROID setup spanning zero-shot manipulation and long-horizon chaining, where our router matches or exceeds a stronger model's success rate at up to 65% lower average latency. Ultimately, our results show that naively scaling test-time compute is wasteful, and DIRECT can provide frontier-level embodied planning at a fraction of the cost. Project page can be found at jadee-dao.github.io/direct/.
