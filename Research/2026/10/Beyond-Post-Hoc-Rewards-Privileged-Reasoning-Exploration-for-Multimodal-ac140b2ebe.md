---
title: "Beyond Post-Hoc Rewards: Privileged Reasoning Exploration for Multimodal Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32474"
tags: ["PILOT", "多模态嵌入", "推理探索"]
---

# Beyond Post-Hoc Rewards: Privileged Reasoning Exploration for Multimodal Embeddings

PILOT把推理视为潜变量并做先验后验协同演化，MMEB-V2整体分数提升3.2和3.3分。

[阅读原文](https://arxiv.org/abs/2610.32474)

## 内容

arXiv:2610.32474v1 Announce Type: new
Abstract: Advances in Multimodal Large Language Models (MLLMs) have driven substantial progress in multimodal embeddings. Recent methods exploit generative capabilities by augmenting embedded inputs with self-generated reasoning to produce more informative embeddings. However, conventional retrieval supervision for training embedding models specifies pairwise relevance relations without explicitly guiding the reasoning used for input augmentation. Such reasoning is neither directly observed nor uniquely determined by the input, allowing multiple plausible traces to introduce semantic cues of varying retrieval utility. Existing approaches largely optimize reasoning conditioned on the input alone, limiting the exploration of retrieval-relevant traces. We introduce PILOT, a framework that models reasoning as a latent variable and instantiates its prior and posterior distributions as distinct reasoning modes of a shared MLLM. The prior conditions only on the input, whereas the posterior uses additional training-time relational evidence to guide reasoning exploration. To translate the posterior's broader exploration into inference-time improvements, we derive an importance-weighted variational objective and instantiate it as a prior-posterior co-evolution framework that improves both modes under a shared inference-compatible reward while selectively transferring posterior trajectories to the prior according to their utility and prior reachability. On the 78-task MMEB-V2 benchmark, PILOT outperforms the primary baseline across all 12 task groups at both 2B and 7B parameters, improving overall scores by 3.2 and 3.3 points, respectively, with the largest gains in visual-document retrieval (+6.1 and +6.4 points). Our results show that relational supervision is most valuable not as a post-hoc reward but as a signal for shaping how reasoning is explored in training reasoning-enhanced embedding models.
