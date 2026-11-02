---
title: "MoETok: Sparse Expert Routing for 1D Visual Tokenizers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41992"
tags: ["MoETok", "视觉分词器", "稀疏专家"]
---

# MoETok: Sparse Expert Routing for 1D Visual Tokenizers

提出MoETok用稀疏专家路由1D视觉token，在重建、语义表示和自回归生成上优于稠密分词器。

[阅读原文](https://arxiv.org/abs/2610.41992)

## 内容

arXiv:2610.41992v1 Announce Type: new
Abstract: Modern visual tokenizers aim to preserve fine-grained visual details while learning high-level semantic representations for downstream generation and understanding. Query-based 1D visual tokenizers encode images into flexible latent sequences, yet how individual learnable queries gather and encode image information remains poorly understood. We reveal that these queries spontaneously develop complementary roles under semantic supervision: a small set of Content queries captures high-level semantic information, while a larger set of Detail queries preserves fine-grained visual details for reconstruction. To adapt token processing to these heterogeneous roles, we introduce MoETok, a 1D visual tokenizer that routes tokens through sparsely activated experts. Jointly optimized with reconstruction and semantic objectives, the router learns role-specialized processing paths adapted to each token's representation. Across model scales and token budgets, MoETok consistently improves reconstruction, semantic representation, and autoregressive generation over dense tokenizers under matched supervision and active computation. On ImageNet, it combines strong reconstruction and semantic representation with state-of-the-art class-conditional generation within the 1D tokenizer family. We further validate MoETok at scale in a unified autoregressive model jointly trained for understanding and generation with a next-token cross-entropy objective. The resulting model combines competitive visual understanding with state-of-the-art generation among unified discrete models, matching or surpassing diffusion-based models such as BAGEL and Qwen-Image on benchmarks including DPG-Bench (87.61), GenEval2 (40.04 GM), and WISE (0.49).
