---
title: "Text-to-Image Generative Modeling Without Language Pretraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26863"
tags: ["Halcyon", "无语言预训练", "T2I"]
---

# Text-to-Image Generative Modeling Without Language Pretraining

提出从零训练的早期融合多模态自回归模型Halcyon，表明文生图无需语言预训练，预训练算力省275倍。

[阅读原文](https://arxiv.org/abs/2610.26863)

## 内容

arXiv:2610.26863v1 Announce Type: cross
Abstract: Modern text-to-image (T2I) systems use internet-scale language pretraining for text-conditioned image generation. We ask whether language pretraining is necessary for strong T2I generation. We introduce Halcyon, a family of early-fusion multimodal autoregressive models pretrained entirely from scratch on GPIC, a dataset of 100M image-text pairs. Halcyon-0.52B outperforms LlamaGen-XL/8 (48.0 vs. 63.3 gFD) with 18.2$\times$ less pretraining compute. Further, Halcyon-1.6B outperforms JiT-T2I-XXL/8++ (35.3 vs. 41.0 gFD) with 275$\times$ less pretraining compute. Controlled experiments show that text-only pretraining does not improve T2I generation. Halcyon also learns image captioning by replacing caption dropout with I2T supervision, maintaining competitive T2I generation quality under the same pretraining budget. We show that strong T2I systems can be trained from scratch without internet-scale language pretraining. Code and models are available at https://cs.stanford.edu/~keshik/halcyon
