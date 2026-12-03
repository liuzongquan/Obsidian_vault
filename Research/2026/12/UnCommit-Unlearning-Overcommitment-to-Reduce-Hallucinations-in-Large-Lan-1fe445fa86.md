---
title: "UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03002"
tags: ["UnCommit", "幻觉缓解", "弃答"]
---

# UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models

提出UnCommit后训练框架抑制过度承诺，误答率比最强基线低9.6个百分点。

[阅读原文](https://arxiv.org/abs/2612.03002)

## 内容

arXiv:2612.03002v1 Announce Type: cross
Abstract: Large language models often hallucinate, producing fluent yet incorrect answers rather than acknowledging uncertainty. A large body of prior work mitigates this problem by improving model capability and factual grounding, incorporating external evidence, and encouraging abstention under uncertainty. Despite these efforts, recent research suggests that, even with error-free training data and explicit abstention examples, models retain a persistent tendency to generate plausible but unsupported continuations under common training and evaluation practices. We call this tendency overcommitment. We propose Unlearning Overcommitment (UnCommit), a post-training framework that treats overcommitment as a behavioural tendency to be suppressed, thereby reducing hallucinated answers. UnCommit estimates a low-dimensional representation subspace in which overcommitment is distinguishable from legitimate answering and general instruction-following, then trains a lightweight LoRA adapter to redirect overcommitted representations toward abstention while preserving desired behaviours. Across dense and Mixture-of-Experts (MoE) models and diverse benchmarks, UnCommit reduces hallucinations through appropriate abstention, achieving a 9.6-percentage-point reduction in false commitment rate over the strongest baseline, while also reducing hallucinated responses on unseen factual benchmarks and largely preserving legitimate answering behaviour.
