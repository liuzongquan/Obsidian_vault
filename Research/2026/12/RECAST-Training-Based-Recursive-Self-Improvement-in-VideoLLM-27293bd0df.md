---
title: "RECAST: Training-Based Recursive Self-Improvement in VideoLLM"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40290"
tags: ["RECAST", "视频推理", "递归自改进"]
---

# RECAST: Training-Based Recursive Self-Improvement in VideoLLM

提出基于训练的递归自改进框架RECAST，7B模型在九个视频基准领先开源模型。

[阅读原文](https://arxiv.org/abs/2611.40290)

## 内容

arXiv:2611.40290v1 Announce Type: cross
Abstract: Reliable video reasoning requires fine-grained feedback beyond sparse task rewards and local teacher preferences. We propose RECAST (Recursive Evolution through Chunk-Aware Student Training), a training-based recursive self-improvement framework alternating reward learning and teacher-guided optimization to renew an evidence-conditioned self-teacher from reward-induced policy changes. Future-Aware Semantic Credit (FASC) reweights sampled-token advantages using feedback from current and later semantic chunks, while Outcome-Grounded Decision Refinement (ODR) refines alternatives through reward-scored student continuations. We construct RECAST-100k, a 100,000-example dataset enriched with spatiotemporal evidence to support this training. Across nine benchmarks in video reasoning, temporal grounding, and general video understanding, RECAST-7B leads all compared open-source models, averaging 50.8 in reasoning-and-grounding and 65.0 in general-video understanding; ablations confirm complementary benefits and sustained teacher-renewal gains, while improvements across tasks and model scales highlight RECAST as a broadly applicable training path for recursive self-improvement in VideoLLMs.
