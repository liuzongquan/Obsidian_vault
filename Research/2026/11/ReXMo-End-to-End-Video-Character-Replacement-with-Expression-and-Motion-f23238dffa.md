---
title: "ReXMo: End-to-End Video Character Replacement with Expression and Motion Preservation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04633"
tags: ["ReXMo", "视频换角", "上下文扩散"]
---

# ReXMo: End-to-End Video Character Replacement with Expression and Motion Preservation

端到端视频角色替换框架，用配对三元组监督与表情增强适配器保持表演一致性。

[阅读原文](https://arxiv.org/abs/2611.04633)

## 内容

arXiv:2611.04633v1 Announce Type: new
Abstract: Video character replacement aims to replace actors while preserving facial expressions, motions, and scene dynamics. Existing methods typically rely on masked generation with pose guidance, limiting fine-grained expression and motion preservation in complex scenes. We propose ReXMo, an end-to-end framework that supports single-, multi-, and selective character replacement scenarios. ReXMo introduces paired triplet supervision, where synthesized driving videos and original videos share identical performances but different identities, enabling scalable training through synthetic data generation. An In-Context Diffusion Transformer learns identity transformation by jointly conditioning on driving videos, reference identities, and text prompts, while an Expression Enhancement Adapter improves facial expression preservation in multi-person scenes. Extensive experiments demonstrate that ReXMo outperforms existing methods in identity fidelity, motion consistency, expression preservation, and visual quality. Our dataset and code will be publicly released.
