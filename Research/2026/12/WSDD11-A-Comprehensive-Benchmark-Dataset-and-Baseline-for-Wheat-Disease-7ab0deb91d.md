---
title: "WSDD11: A Comprehensive Benchmark Dataset and Baseline for Wheat Disease Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05085"
tags: ["小麦病害", "WSDD11", "CLIP适配"]
---

# WSDD11: A Comprehensive Benchmark Dataset and Baseline for Wheat Disease Recognition

发布6575张11类小麦病害基准WSDD11，并提出文本引导的TGDA-CLIP，在自建与三个公开基准上最优。

[阅读原文](https://arxiv.org/abs/2612.05085)

## 内容

arXiv:2612.05085v1 Announce Type: new
Abstract: Wheat disease recognition is critical for crop yield improvement and global food security. However, existing wheat disease datasets often suffer from limited category coverage, sample redundancy, or annotation errors, limiting their representation of the visual diversity of wheat diseases. To address these limitations, we introduce Wheat Surface Disease Dataset 11 (WSDD11), a comprehensive benchmark comprising 6,575 images across 11 categories of common wheat diseases, providing diverse and reliably annotated samples. Wheat disease images exhibit substantial variation across temporal stages and lesion appearance scales, while showing high visual similarity across different disease categories. These challenges make it difficult for uni-modal visual representations to simultaneously maintain intra-disease semantic consistency and capture subtle inter-disease distinctions. To this end, we propose Text-guided Disease Adaptation of CLIP (TGDA-CLIP), utilizing CLIP's cross-modal alignment capability to enhance disease-specific visual representation learning under the guidance of textual semantics. Technically, TGDA-CLIP leverages Residual Stage Adapter to make CLIP image encoder sensitive to wheat diseases. To obtain refined disease-specific features, we employ position-aware learnable text prompts to interact with visual representations. The prompts can extract shared lesion patterns from visual evidence, while leveraging position encodings to dynamically recalibrate their lesion-specific vectors. Furthermore, to mitigate the training-inference discrepancy introduced by text prompts, we design Global Dual Distillation to transfer refined disease-specific knowledge back to the original CLIP visual branch, acquiring an implicit text-descriptive capacity. Extensive experiments verify that TGDA-CLIP outperforms state-of-the-art methods on WSDD11 and three public plant disease benchmarks.
