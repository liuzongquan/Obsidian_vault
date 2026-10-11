---
title: "DEX: Digit-Level Early Exit for Energy-Efficient MSDF Neural Network Inference"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11748"
tags: ["DEX", "最高有效位优先", "早期退出"]
---

# DEX: Digit-Level Early Exit for Energy-Efficient MSDF Neural Network Inference

提出MSDF加速器DEX用于量化U-Net分割，数字周期减少38.38%，Dice仅由81.20%降至80.58%。

[阅读原文](https://arxiv.org/abs/2610.11748)

## 内容

arXiv:2610.11748v1 Announce Type: cross
Abstract: U-Net inference for brain-tumor segmentation requires billions of multiply-accumulate operations, motivating hardware that can reduce computation dynamically rather than relying only on fixed precision or static model compression. Most-significant-digit-first (MSDF) arithmetic exposes the leading digits of a result during computation, enabling output-dependent decisions before the full value is generated. This paper presents an MSDF accelerator for quantized U-Net segmentation with a two-stage grouped processing element supporting signed INT8 operands and in-stream bias accumulation. Four runtime mechanisms operate directly on the output digit stream: exact early negative detection (END) in ReLU layers, exact sign-only decision making in the segmentation head, calibrated low-order-digit skipping, and calibrated pruning. The two approximate mechanisms are selected offline under an accuracy constraint, while execution requires only lightweight control and does not modify the stored weights. On a residual U-Net trained with nnU-Net for BraTS, the proposed mechanisms reduce digit cycles by 38.38\% while achieving a mean Dice score of 80.58\% on 73 held-out cases, compared with 81.20\% for the floating-point model; the exact mechanisms alone reduce cycles by 18.79\% without altering the quantized output. Synthesized in 45~nm, the processing element operates at 500~MHz, occupies 0.858~mm$^2$, and consumes 0.726~mJ per $192\times192$ patch under switching-activity-annotated power analysis. A projected eight-output accelerator with shared activation delivery achieves 16.6~ms latency and 1.67~mJ per patch.
