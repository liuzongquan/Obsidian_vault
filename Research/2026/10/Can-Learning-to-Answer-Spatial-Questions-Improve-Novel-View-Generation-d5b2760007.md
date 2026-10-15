---
title: "Can Learning to Answer Spatial Questions Improve Novel-View Generation?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20610"
tags: ["Ask4NV", "新视角生成", "空间问答"]
---

# Can Learning to Answer Spatial Questions Improve Novel-View Generation?

提出Ask4NV，用统一多模态模型联合训练3D语言理解与新视角生成，验证理解监督可提升跨视图对应与生成一致性。

[阅读原文](https://arxiv.org/abs/2610.20610)

## 内容

arXiv:2610.20610v1 Announce Type: new
Abstract: Generating novel views from limited observations requires preserving both the appearance and spatial structure of a scene. Although recent approaches exploit fine-grained geometric cues, they do not explicitly model high-level semantic and spatial properties such as object identity, attributes, and inter-object relationships. In this work, we investigate whether 3D language understanding can provide complementary supervision for novel-view generation. We introduce Ask4NV, built on a pretrained unified multimodal model with a Mixture-of-Transformers (MoT) architecture. Our model incorporates camera geometry into both VAE and ViT representations and leverages understanding features during generation through joint self-attention with a modality-aware attention masking strategy. Experiments demonstrate strong image quality and geometric consistency in novel-view generation, alongside competitive 3D language understanding. Further analysis shows that joint training improves cross-view correspondence in VAE representations and similarity in a 3D-aware feature space.
