---
title: "Streamline pathology foundation model by cross-magnification distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.23097"
tags: ["XMAG", "病理基础模型", "跨放大蒸馏"]
---

# Streamline pathology foundation model by cross-magnification distillation

提出跨放大蒸馏病理基础模型XMAG，实现30倍处理加速。

[阅读原文](https://arxiv.org/abs/2509.23097)

## 内容

arXiv:2509.23097v4 Announce Type: replace
Abstract: Foundation models (FM) have transformed computational pathology but remain computationally prohibitive for clinical deployment due to their massive parameter counts and high-magnification processing requirements. Here, we introduce XMAG, a lightweight FM developed through corss-magnification distillation that transfers knowledge from state-of-the-art 20x magnification teacher to an efficient 5x magnification student architecture. XMAG employs a compact backbone and operates entirely at 5x, requiring 11.3 times fewer patches per whole slide image (WSI) compared to existing approaches. Our Novel distillation framework incorporates dual-level knowledge transfer, aligning both global image representations and local spatial token mapping. We trained XMAG on 3.49 million images curated from publicly available datasets and evaluated performance across six clinically relevant histopathology analysis tasks spanning multiple cancer types. XMAG achieved diagnostic accuracy within 1% of substantially larger foundation models while delivering 30-fold processing acceleration, reaching 8.8 WSIs per minute processing speed. Our cross-institutional validation confirmed robust generalization. Further, we developed an end-to-end training strategy to further boost our model's performance to approach the larger FMs' performance. These results establish cross-magnification distillation as a viable approach for deploying FM capabilities in resource-constrained clinical environments, potentially enabling real-time pathology AI integration.
