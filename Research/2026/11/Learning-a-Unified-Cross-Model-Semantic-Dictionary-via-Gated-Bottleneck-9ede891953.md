---
title: "Learning a Unified Cross-Model Semantic Dictionary via Gated Bottleneck Sparse Autoencoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10503"
tags: ["GB-SAE", "稀疏自编码器", "跨模型可解释性"]
---

# Learning a Unified Cross-Model Semantic Dictionary via Gated Bottleneck Sparse Autoencoders

提出GB-SAE，联合学习共享与私有稀疏字典，实现跨模型统一可解释特征复用。

[阅读原文](https://arxiv.org/abs/2611.10503)

## 内容

arXiv:2611.10503v1 Announce Type: cross
Abstract: Foundation models pretrained on similar data distributions tend to learn overlapping semantic structure, but their representations are distinct due to different model architecture, pretraining objectives and protocols. This prevents unified interpretability and cross-model feature reuse. Existing approaches extract interpretable concepts from individual models and align these concepts in a shared coordinate system using cross-reconstruction objectives, but the alignment only applies to latent coordinates while the concepts themselves remain model-specific and cannot be shared or reused. This paper introduces the Gated Bottleneck Sparse Autoencoder (GB-SAE), which casts unified cross-model interpretability as a representation factorization problem and solves it by simultaneously learning a unified shared dictionary and multiple private model-specific dictionaries via a gated bottleneck sparse autoencoder framework. The shared dictionary encodes the cross-model common semantic structure in unified concepts that are reusable across all participating models (and beyond), while each private dictionary comprises residual concepts that capture model-specific biases. We evaluate GB-SAE with distinct foundation models including ViT, SigLIP, DINOv2, and ConvNeXt. GB-SAE demonstrates superior reconstruction capability, unified and faithful interpretability, strong reusability and generalization to unseen models and downstream tasks. The code is available at https://github.com/trustAIoT/GB-SAE\_NeurIPS.
