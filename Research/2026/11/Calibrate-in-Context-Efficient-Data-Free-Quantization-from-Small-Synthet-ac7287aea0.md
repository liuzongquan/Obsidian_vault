---
title: "Calibrate in Context: Efficient Data-Free Quantization from Small Synthetic Pools"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25711"
tags: ["无数据量化", "功能网格校准", "W4A4"]
---

# Calibrate in Context: Efficient Data-Free Quantization from Small Synthetic Pools

提出功能网格校准FGC，仅用1000张合成图即在18个W4A4/W5A5设置上超过MimiQ。

[阅读原文](https://arxiv.org/abs/2611.25711)

## 内容

arXiv:2611.25711v1 Announce Type: new
Abstract: We enable accurate low-bit recovery from small synthetic pools by improving both image synthesis and student preparation. A grid with lower local response error can incur greater error in the student's block context. Functional Grid Calibration (FGC) selects activation scales and integer offsets against full-precision responses constructed from the student's current block input. With weights fixed during calibration, FGC evaluates candidates only at their consuming operators, bringing block context to calibration at nearly local-scoring cost. For DeiT and ViT, progressive inversion updates the same images through increasingly deep teacher prefixes. With 1,000 images, the complete pipeline exceeds MimiQ's reported accuracy in all 18 W4A4/W5A5 settings across nine backbones. With 256 images, DeiT-S and ViT-S reach 68.20% and 66.90% ImageNet top-1 accuracy at W4A4 in 26-27 minutes on one RTX 5090. The pipeline outperforms strengthened 1K-image MimiQ by 13.03 and 24.36 percentage points at lower preparation cost and the same recovery-update count. The same low-budget checkpoints retain their advantage on ImageNetV2.
