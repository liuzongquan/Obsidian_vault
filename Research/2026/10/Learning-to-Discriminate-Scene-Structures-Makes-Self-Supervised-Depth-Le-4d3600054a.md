---
title: "Learning to Discriminate Scene Structures Makes Self-Supervised Depth Learning Scalable"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23600"
tags: ["MaSS", "自监督深度", "跨域泛化"]
---

# Learning to Discriminate Scene Structures Makes Self-Supervised Depth Learning Scalable

提出MaSS，将结构表示通路与上下文特征解耦并用场景结构判别目标训练，使自监督单目深度支持混合域训练。

[阅读原文](https://arxiv.org/abs/2610.23600)

## 内容

arXiv:2610.23600v1 Announce Type: new
Abstract: Self-supervised monocular depth estimation is appealing for its potential to scale with unlabeled data, yet existing methods often degrade when trained on diverse scenes. This study finds that, under self-supervision, models tend to encode dataset-specific structural biases rather than transferable scene geometry, leading to cross-domain optimization conflicts. To address this issue, this study proposes the MaSS framework, aiming to make self-supervised depth learning scalable to diverse data. MaSS introduces a dedicated structural representation pathway explicitly decoupled from contextual features, which is guided by a novel scene-structure discrimination objective to learn generalized, layout-aware structural representations for depth decoding. Trained and evaluated on four diverse datasets, both individually and jointly, MaSS substantially outperforms prior self-supervised methods and is the first to consistently benefit from mixed-domain training. Zero-shot evaluation on eight additional datasets further demonstrates its remarkable generalizability, particularly on those entirely out-of-distribution scenes. The source code is publicly available at https://mias.group/MaSS.
