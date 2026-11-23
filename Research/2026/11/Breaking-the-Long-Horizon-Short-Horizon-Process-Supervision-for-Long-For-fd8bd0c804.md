---
title: "Breaking the Long Horizon: Short-Horizon Process Supervision for Long-Form Generation in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27348"
tags: ["SH-PRM", "长文本生成", "过程监督"]
---

# Breaking the Long Horizon: Short-Horizon Process Supervision for Long-Form Generation in LLMs

提出分段短视界过程奖励SH-PRM，在长文本生成上稳定优于结果级监督。

[阅读原文](https://arxiv.org/abs/2611.27348)

## 内容

arXiv:2611.27348v1 Announce Type: new
Abstract: Long-form generation is increasingly important for agentic LLM systems, yet current reinforcement learning methods typically optimize an entire document with a single outcome-level reward. This delayed and coarse-grained supervision makes it difficult to localize errors and assign credit across semantically distinct parts of the output. To address this, we propose a short-horizon framework that reformulates long-form generation through semantic decomposition into segment-level decisions. Each segment is generated with prefix-conditioned context, allowing cross-segment coherence to be preserved while keeping supervision local. The generated segments are then scored with rubric-based rewards for adherence, coherence, and relevance, enabling explicit local supervision at the segment level. These local rewards are used to compute step-wise advantages, yielding localized policy updates. To isolate the effect of supervision granularity, we instantiate both outcome-level supervision and our short-horizon process reward method (SH-PRM) under the same GRPO framework. Across multiple LLMs and two long-form generation benchmarks, SH-PRM consistently outperforms outcome-level supervision and strong inference-time baselines under the same optimizer and comparable budgets. Further analyses suggest that these gains primarily arise from improved credit assignment. Overall, our results suggest that aligning supervision granularity with the semantic structure of long-form generation is an effective design principle for long-form LLM training.
