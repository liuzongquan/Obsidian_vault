---
title: "SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02106"
tags: ["SCORE", "混合精度", "多模态对齐"]
---

# SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing

提出语义流校正驱动的动态混合精度路由SCORE，在2至7比特预算下保持跨模态语义对齐。

[阅读原文](https://arxiv.org/abs/2612.02106)

## 内容

arXiv:2612.02106v1 Announce Type: cross
Abstract: Multimodal alignment connects vision and language through shared semantic representations, providing a foundation for multimodal retrieval and understanding. Quantization offers an effective approach to deploying multimodal models under different storage and computational constraints. However, existing quantization methods often overlook the accumulation of quantization errors across successive network blocks, which can distort semantic flow trajectories and disrupt cross-modal alignment. Moreover, the semantic flows at the outputs of different blocks vary substantially in their sensitivity to quantization precision, making it difficult for static quantization strategies to exploit this input dependence. To address these challenges, we propose SCORE, a semantic-flow-correction-driven dynamic mixed-precision routing framework that integrates adaptive precision allocation, flow-matching-based blockwise semantic correction, and alignment-risk optimization under precision constraints. Specifically, SCORE dynamically selects blockwise computation paths with different bitwidths for individual queries and introduces bitwidth-conditioned flow matching to correct quantized representations at each block, thereby mitigating the accumulation and propagation of quantization errors through subsequent blocks. Through dynamic routing, SCORE transforms quantization perturbations that would otherwise impair semantic representations into input-adaptive computational flexibility, creating richer semantic trajectories under shared weights and unlocking the representational potential of low-precision models to enhance cross-modal semantic expressiveness. Experiments across diverse vision-language models show that SCORE consistently preserves cross-modal semantic alignment under precision budgets ranging from 2 to 7 bits.
