---
title: "How Do DiTs Denoise? An Aggregator-Predictor View of Attention and MLPs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.29854"
tags: ["DiT可解释性", "聚合-预测框架", "KV共享"]
---

# How Do DiTs Denoise? An Aggregator-Predictor View of Attention and MLPs

提出聚合-预测框架分解DiT去噪，发现注意力选中的上下文可跨模型迁移、层间可共享单一KV库。

[阅读原文](https://arxiv.org/abs/2610.29854)

## 内容

arXiv:2610.29854v2 Announce Type: replace
Abstract: Local denoising helps explain diffusion generalization. How do diffusion transformers (DiTs) implement it? Our aggregator--predictor framework decomposes population local denoising into context aggregation and patch prediction. Single-layer algebra motivates treating attention and MLP as estimators of these quantities. We test this view on pixel DiTs and pretrained U-ViT, JiT, and latent flow models across datasets and resolutions from $64\times64$ to $256\times256$. We find that (1) attention-selected context transfers across models, and adapting the selected context to each noisy image improves denoising at low noise; (2) DiTs can share a single learned key--value bank across layers for patch prediction while retaining generation quality comparable to DiTs with a separate MLP in each layer; and (3) across related face domains, transplanting jointly adapted QK preserves more source-associated appearance, while transplanting adapted VO+MLP produces more target-associated appearance. Motivated by these findings, we test matched-budget fine-tuning on MetFaces. Across three backbones, adapting VO, MLP, or both with QK frozen yields competitive generation quality, while adapting QK alone performs worse. These results illustrate how DiT components can be reused, replaced, and adapted.
