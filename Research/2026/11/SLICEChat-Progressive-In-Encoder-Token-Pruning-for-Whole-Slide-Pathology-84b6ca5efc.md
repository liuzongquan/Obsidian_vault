---
title: "SLICEChat: Progressive In-Encoder Token Pruning for Whole-Slide Pathology Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.24894"
tags: ["SLICEChat", "病理WSI", "token剪枝"]
---

# SLICEChat: Progressive In-Encoder Token Pruning for Whole-Slide Pathology Language Models

提出SLICEChat，在病理全切片MLLM编码器内渐进剪枝token，提升效率并保持准确率。

[阅读原文](https://arxiv.org/abs/2609.24894)

## 内容

arXiv:2609.24894v2 Announce Type: replace-cross
Abstract: Whole-slide pathology images (WSIs) contain gigapixel-scale visual content, creating a major scalability challenge for slide-level multimodal large language models (MLLMs). Existing approaches process thousands of patch tokens and typically apply compression only after slide encoding, leaving multimodal attention computationally expensive. We introduce SLICEChat, a slide-level MLLM that integrates progressive token pruning within a hybrid Mamba--Transformer slide encoder. Mamba layers enable efficient long-range propagation, while Transformer layers preserve global interactions as the sequence is progressively shortened. Between stages, language-supervised, region-aware pruning removes spatially coherent low-utility regions under a controlled keep-rate schedule, producing compact slide representations before multimodal fusion. On SlideBench VQA, SLICEChat achieves 79.84% accuracy on TCGA and 59.09% on BCNB cohorts, outperforming prior slide-level pathology MLLMs, and achieves the highest overall WSI-Bench metrics. It also provides competitive memory usage and the inference latency among the evaluated models. These results demonstrate accurate and computationally efficient multimodal reasoning over gigapixel WSIs.
