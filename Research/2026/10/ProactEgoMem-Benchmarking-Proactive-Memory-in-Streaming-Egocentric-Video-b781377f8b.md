---
title: "ProactEgoMem: Benchmarking Proactive Memory in Streaming Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30089"
tags: ["ProactEgoMem", "主动记忆", "第一视角视频"]
---

# ProactEgoMem: Benchmarking Proactive Memory in Streaming Egocentric Video

提出流式第一视角视频主动记忆基准ProactEgoMem，含信息捕获、状态跟踪与位置跟踪三任务，最强模型仍未兼顾及时与准确。

[阅读原文](https://arxiv.org/abs/2610.30089)

## 内容

arXiv:2610.30089v1 Announce Type: new
Abstract: Today's multimodal assistants are typically prompted to interpret the visual evidence presented to them. To offload the cognitive burden of remembering across long horizons, wearable assistants should instead proactively acquire and maintain useful memory as the user's surroundings evolve. Doing so on the user's behalf requires identifying what matters, understanding the scene in real time, and initiating memory maintenance in the background while the user stays focused on their activities. We introduce ProactEgoMem, a benchmark that evaluates proactive memory in streaming egocentric video. Three tasks ground the evaluation in ambient environmental needs: Information Capture (IC) preserves transient yet dense visual information, State Tracking (ST) follows changing object states, and Location Tracking (LT) records object movements. The benchmark defines its protocol at two levels of proactiveness: the Notification Level asks for a single timely notification that satisfies the user's intent, while the deeper Intervention Level asks the agent to maintain memory on the user's behalf through an active start-to-stop tool lifecycle. Parallel ProactEgoMem-Daily and ProactEgoMem-Sci tracks contain 300/100 clips covering daily and scientific use cases, paired with 1000/500 questions in ProactEgoMem-QA, which measures the quality of the proactively acquired memory. Across proprietary, open-source, video-language, and streaming baselines, even the strongest models fail to capture memory both timely and accurately. ProactEgoMem provides a rigorous evaluation foundation for proactive multimodal assistance and for video agents that co-exist with their users.
