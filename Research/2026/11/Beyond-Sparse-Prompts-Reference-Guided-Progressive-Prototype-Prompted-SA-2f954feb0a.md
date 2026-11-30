---
title: "Beyond Sparse Prompts: Reference-Guided Progressive Prototype-Prompted SAM for Vessel Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37682"
tags: ["RPP-SAM", "血管分割", "SAM"]
---

# Beyond Sparse Prompts: Reference-Guided Progressive Prototype-Prompted SAM for Vessel Segmentation

RPP-SAM在解码各上采样阶段注入血管原型提示，并检索参考图估计原型，20个数据集上Dice提升2.78点。

[阅读原文](https://arxiv.org/abs/2611.37682)

## 内容

arXiv:2611.37682v1 Announce Type: cross
Abstract: Vessel segmentation across diverse anatomies and imaging modalities remains challenging due to complex vascular morphologies, large-scale variations, and low contrast. Although foundation models such as the Segment Anything Model (SAM) have shown promising generalization, their conventional sparse prompting at the initial decoding stage provides limited guidance for recovering fine vascular structures. Moreover, the original decoder struggles to preserve tiny vessels and fine-grained details. In this work, we go beyond conventional sparse prompting by proposing reference-guided progressive prototype-prompted SAM (RPP-SAM) for 2D vessel segmentation. It incorporates vascular prompt embeddings into every upsampling stage through a dedicated attention mechanism, enabling progressive refinement of multi-scale vascular features during decoding. However, vascular prototypes typically require ground-truth masks, which are unavailable during inference. To address this, we propose reference-guided vascular prototype learning, which estimates query-specific prototypes from top-$k$ vascular reference graphs retrieved from a database, eliminating the need for query mask annotations at inference. Together, these components enable fully automatic segmentation while preserving fine-grained vascular characteristics. Extensive experiments on 20 public datasets across multiple anatomies and imaging modalities demonstrate that RPP-SAM consistently outperforms existing general medical and vessel-specific segmentation foundation models, improving the overall Dice and IoU by 2.78 and 4.45 percentage points on average, respectively. Code and model weights will be publicly released.
