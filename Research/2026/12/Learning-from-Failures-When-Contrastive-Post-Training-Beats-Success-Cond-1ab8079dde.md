---
title: "Learning from Failures: When Contrastive Post-Training Beats Success Conditioning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39411"
tags: ["对比后训练", "成功条件", "失败学习"]
---

# Learning from Failures: When Contrastive Post-Training Beats Success Conditioning

分析成功条件SFT与成功失败对比学习的组合，刻画对比项何时优于仅用成功轨迹，并在生成式检索中验证。

[阅读原文](https://arxiv.org/abs/2611.39411)

## 内容

arXiv:2611.39411v1 Announce Type: cross
Abstract: Post-training a language model from rollouts with binary outcomes has two standard recipes: supervised fine-tuning (SFT) on the successful rollouts (success conditioning), and pairwise contrastive learning on success--failure pairs. In practice contrastive and SFT losses are combined, and the combination is often reported to work best, but there is little theory of when and why. We analyze the combined family: a margin-based contrastive term plus a weighted success conditioning term on successful rollouts using a contextual bandit setup with binary rewards. We characterize when adding the contrastive term improves on success conditioning, from expected reward to ranking-based metrics (commonly used in generative retrieval). We study both unweighted and DPO-style reference-reweighted variants of contrastive losses, and characterize how the base policy's alignment with action rewards determines their relative performance. We validate our theoretical results via synthetic experiments and also in the real-world context of generative retrieval.
