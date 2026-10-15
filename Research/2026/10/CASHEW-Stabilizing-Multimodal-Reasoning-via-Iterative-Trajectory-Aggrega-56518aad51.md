---
title: "CASHEW: Stabilizing Multimodal Reasoning via Iterative Trajectory Aggregation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.08010"
tags: ["CASHEW", "多模态推理", "轨迹聚合"]
---

# CASHEW: Stabilizing Multimodal Reasoning via Iterative Trajectory Aggregation

论文提出CASHEW与CASHEW-RL，通过迭代聚合多候选推理轨迹并用GSPO训练，在13个基准上提升多模态推理稳定性。

[阅读原文](https://arxiv.org/abs/2601.08010)

## 内容

arXiv:2601.08010v4 Announce Type: replace
Abstract: Vision-language models achieve strong performance across a wide range of multimodal understanding and reasoning tasks, yet their multi-step reasoning remains unstable. Repeated sampling over the same input often produces divergent reasoning trajectories and inconsistent final predictions. To address this, we introduce two complementary approaches inspired by test-time scaling: (1) CASHEW, an inference-time framework that stabilizes reasoning by iteratively aggregating multiple candidate trajectories into higher-quality reasoning traces, with visual verification of object presence providing grounding cues during aggregation, and (2) CASHEW-RL, a learned variant that internalizes this aggregation behavior within a single model. CASHEW-RL is trained using Group Sequence Policy Optimization (GSPO) with a composite reward that encourages correct answers grounded in minimal yet sufficient visual evidence, while adaptively allocating reasoning effort based on task difficulty. This training objective enables robust self-aggregation at inference. Extensive experiments on 13 image understanding, video understanding, and video reasoning benchmarks show significant performance improvements, with CASHEW/CASHEW-RL achieving average gains of +4.1/+5.3 percentage points on Qwen3-VL-4B and +2.6/+3.0 percentage points on Qwen3-VL-8B, respectively.
