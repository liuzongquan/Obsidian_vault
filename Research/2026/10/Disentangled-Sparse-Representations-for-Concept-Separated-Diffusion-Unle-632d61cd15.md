---
title: "Disentangled Sparse Representations for Concept-Separated Diffusion Unlearning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.12122"
tags: ["SAEParate", "扩散模型卸载", "稀疏自编码器"]
---

# Disentangled Sparse Representations for Concept-Separated Diffusion Unlearning

SAEParate用概念感知对比学习分离SAE潜在特征，在UnlearnCanvas风格-物体联合卸载上达最优。

[阅读原文](https://arxiv.org/abs/2605.12122)

## 内容

arXiv:2605.12122v2 Announce Type: replace-cross
Abstract: Unlearning specific concepts in text-to-image diffusion models has become increasingly important for preventing undesirable content generation. Among prior approaches, sparse autoencoder (SAE)-based methods have attracted attention due to their ability to suppress target concepts through lightweight manipulation of latent features, without modifying model parameters. However, SAEs trained primarily for sparse reconstruction do not explicitly enforce concept-wise separation, allowing semantically related concepts to share latent features. To address this, we propose SAEParate, which explicitly separates semantically overlapping concepts in the SAE latent space through concept-aware contrastive learning, supported by cross-attention-guided spatial aggregation that emphasizes concept-relevant regions. In addition, we enhance the encoder with a nonlinear transformation to increase its expressive capacity under this separation objective, enabling more concept-discriminative latent representations. Experiments on UnlearnCanvas demonstrate state-of-the-art performance, with particularly strong gains in joint style-object unlearning, a challenging setting where existing methods suffer from severe interference between target and non-target concepts.
