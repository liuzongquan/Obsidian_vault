---
title: "Same Concept, Different Directions: Cross-Modal Feature Heterogeneity in Sparse Autoencoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29888"
tags: ["稀疏自编码器", "跨模态异质性", "CLIP"]
---

# Same Concept, Different Directions: Cross-Modal Feature Heterogeneity in Sparse Autoencoders

揭示同一概念在图文模态下SAE特征方向不一致的跨模态异质性，提出模态专属SAE加事后对齐以提升检索。

[阅读原文](https://arxiv.org/abs/2606.29888)

## 内容

arXiv:2606.29888v2 Announce Type: replace-cross
Abstract: Vision-language models map images and text into a joint embedding space. However, these embeddings often entangle multiple semantic features, which limits their interpretability and controllability. While sparse autoencoders have emerged as a useful tool for decomposing these embeddings into monosemantic features, their application to joint embedding spaces has largely relied on an implicit, untested assumption that semantically corresponding features share the same directions across modalities. In this paper, we challenge this assumption by characterizing discrepancies in feature directions for the same concept across image and text modalities, a phenomenon we term cross-modal feature heterogeneity. We demonstrate that this heterogeneity is a key driver of the modality split, where a shared concept activates different latents depending on the modality. This finding further reveals why aligning latent activations alone is insufficient to resolve the underlying feature mismatch. Motivated by this observation, we propose an approach that trains modality-specific sparse autoencoders to preserve each modality's feature geometry, and then aligns corresponding features post hoc. Our method improves reconstruction fidelity and enhances performance in cross-modal retrieval and concept-conditioned retrieval.
