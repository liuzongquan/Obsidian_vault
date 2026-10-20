---
title: "WILSON - Multi-magnification composites as a foundation for patient-level pathology analysis and diagnostic text generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.25123"
tags: ["WILSON", "病理基础模型", "多放大倍率"]
---

# WILSON - Multi-magnification composites as a foundation for patient-level pathology analysis and diagnostic text generation

发布WILSON病理视觉语言基础模型，用多放大倍率复合表征支持患者级分析与诊断文本生成。

[阅读原文](https://arxiv.org/abs/2609.25123)

## 内容

arXiv:2609.25123v2 Announce Type: replace-cross
Abstract: Pathologists examine tissue sections across multiple magnifications and slides, integrating morphological information to establish a diagnosis. In contrast, most pathology foundation models encode thousands of image patches from a single representative ("best") slide and aggregate their features, limiting multiscale and patient-level contextual integration. Here we introduce WILSON, a vision-language foundation model that represents whole-slide images and multi-slide cases through multi-magnification composites. Trained on approximately 189,000 slides spanning 42 organs and 838 diagnostic entities, WILSON enables patient-level analysis, multimodal retrieval and diagnostic text generation. Without task-specific training, WILSON outperformed a dedicated case-level model (macro-F1, 0.52 versus 0.38) and matched substantially larger slide-level models while requiring 400-1,350 times fewer computational operations. End-to-end fine-tuning improved breast cancer subtyping and stromal lymphocyte grading. WILSON also surpassed PRISM in image-text retrieval (recall@1, 75.6% versus 58.1%) and generated diagnostic descriptions that received higher ratings from five board-certified pathologists than competing models. These findings demonstrate that compact, multiscale representations can support computationally efficient, clinically grounded pathology foundation models.
