---
title: "ReVision: Scaling Computer-Use Agents via Temporal Visual Redundancy Reduction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.11212"
tags: ["ReVision", "计算机使用智能体", "视觉冗余"]
---

# ReVision: Scaling Computer-Use Agents via Temporal Visual Redundancy Reduction

用学习式patch选择器去除连续截图冗余，token用量降46%且成功率提升3%，并重估历史的作用。

[阅读原文](https://arxiv.org/abs/2605.11212)

## 内容

arXiv:2605.11212v4 Announce Type: replace
Abstract: Computer-use agents (CUAs) rely on visual observations of graphical user interfaces, where each screenshot is encoded into a large number of visual tokens. As interaction trajectories grow, the token cost increases rapidly, limiting the amount of history that can be incorporated under fixed context and compute budgets. This has resulted in no or very limited improvement in the performance when using history unlike other domains. We address this inefficiency by introducing ReVision, which is used to train multimodal language models on trajectories where redundant visual patches are removed using a learned patch selector that compares patch representations across consecutive screenshots while preserving spatial structure required by the model. Across three benchmarks, OSWorld, WebTailBench, and AgentNetBench, when processing trajectories with 5 history screenshots using Qwen2.5-VL-7B, ReVision reduces token usage by 46% on average while improving success rate by 3% over the no drop baseline. This establishes a clear efficiency gain, enabling agents to process longer trajectories with fewer tokens. With this improved efficiency, we revisit the role of history in CUAs and find that performance continues to improve as more past observations are incorporated when redundancy is removed.
