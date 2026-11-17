---
title: "MoRAE: Flow-Friendly Self-Supervised Latents for Text-to-Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29180"
tags: ["MoRAE", "文本生成动作", "Motion-JEPA"]
---

# MoRAE: Flow-Friendly Self-Supervised Latents for Text-to-Motion Generation

提出MoRAE，将Motion-JEPA自监督特征压缩为紧凑隐空间供流匹配生成，HumanML3D与KIT-ML上FID达SOTA。

[阅读原文](https://arxiv.org/abs/2607.29180)

## 内容

arXiv:2607.29180v2 Announce Type: replace
Abstract: Which latent space should a text-to-motion generator model? We show that a self-supervised motion representation, once compressed, is a better generative space than latents learned by reconstruction. Our approach, MoRAE, is simple: we pre-train a Motion-JEPA encoder that predicts hidden joint trajectories from the rest of the body, and compress its frozen features into a compact latent for a standard flow transformer. Two observations drive this design. First, prediction yields features that capture action semantics and cross-joint structure better than reconstruction. Second, these features are ill-conditioned, and a standard flow transformer generates poorly in them directly. Compressing them into a compact latent makes generation reliable and places cross-joint structure on the directions the flow models most accurately. With a 58M DiT and the standard CLIP text condition, MoRAE achieves state-of-the-art FID on HumanML3D and KIT-ML while maintaining retrieval-based text consistency and diversity close to real motion.
