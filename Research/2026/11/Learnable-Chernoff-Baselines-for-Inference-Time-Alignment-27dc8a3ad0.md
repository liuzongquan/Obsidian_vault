---
title: "Learnable Chernoff Baselines for Inference-Time Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.07738"
tags: ["Chernoff基线", "推理时对齐", "拒绝采样"]
---

# Learnable Chernoff Baselines for Inference-Time Alignment

提出可学习Chernoff基线LCB，用自适应接受概率做拒绝采样，实现高效推理时奖励对齐。

[阅读原文](https://arxiv.org/abs/2602.07738)

## 内容

arXiv:2602.07738v3 Announce Type: replace-cross
Abstract: We study inference-time reward-guided alignment for generative models. Existing methods often rely on either architecture-specific adaptations or computationally costly inference procedures. We introduce Learnable Chernoff Baselines (LCBs) as a method for efficiently and approximately sampling from the exponentially tilted kernels that arise from KL-regularized reward alignment. Using only black-box sampling access to the pretrained model, LCBs implement a form of rejection sampling with adaptively selected acceptance probabilities, which allows fine-grained control over inference-compute scaling. We establish total-variation guarantees to the ideal aligned model, and demonstrate in both continuous and discrete diffusion settings that LCB sampling closely matches ideal rejection sampling while using substantially fewer queries to the pretrained model.
