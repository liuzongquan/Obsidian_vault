---
title: "Token Pruning Needs a Protected Sink Token: Coherent Spatial Aggregation in Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31025"
tags: ["MCTP", "token剪枝", "ViT"]
---

# Token Pruning Needs a Protected Sink Token: Coherent Spatial Aggregation in Vision Transformers

论文提出 Monte Carlo Token Pruning，发现 ViT 剪枝需保留高范数 sink token 才能维持预测一致。

[阅读原文](https://arxiv.org/abs/2611.31025)

## 内容

arXiv:2611.31025v2 Announce Type: replace
Abstract: Vision Transformers (ViTs) are a predominant architecture for computer vision, with token reduction emerging as a popular paradigm to improve their efficiency. Prior work compares reduction algorithms, but not how models respond to them, nor how their response changes with model depth. We propose Monte Carlo Token Pruning (MCTP), which estimates each token's impact on the prediction when tokens are explicitly removed during the forward pass. Applying MCTP to recent pretrained models, we observe that most, such as DINOv3, maintain a similar ranking of token importance at every depth (high Coherent Aggregation), while SigLIP 2 does not. This coherence requires predictions to survive pruning, which depends on keeping high-norm "sink" tokens: prefix tokens are kept by design, while prefix-free SigLIP 2 forms them on patch tokens, which pruning may remove. We show that in removing DINOv3's prefix tokens, its predictions and coherence collapse, while protecting only 5 tokens for SigLIP 2 cuts the token impact outside the object's bounding box by up to 62%. Beyond this, MCTP offers a post-hoc method to evaluate how a pretrained ViT responds to pruning, and suggests that token reduction methods should keep "sinks".
