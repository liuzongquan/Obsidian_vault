---
title: "Improving Image-Based Nutrition Estimation Through Multimodal Food-Item Verification and Recovery"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11144"
tags: ["营养估计", "食物项验证", "MLLM"]
---

# Improving Image-Based Nutrition Estimation Through Multimodal Food-Item Verification and Recovery

提出基于多模态大模型的食物清单与区域验证框架，含至多一次恢复过程，提升质量与能量估计精度。

[阅读原文](https://arxiv.org/abs/2610.11144)

## 内容

arXiv:2610.11144v1 Announce Type: cross
Abstract: Single-image nutrition estimation can fail silently when visible foods are missed. Even when a food is correctly identified, its proposed region may not support portion estimation. We propose a framework that uses multimodal large language models (MLLMs) to inventory visible foods and separately verify food identity and whether each proposed 2D region supports portion estimation. One whole-image review uses these verification results to identify unresolved gaps and omitted foods, triggering at most one targeted recovery pass. Recovered regions are re-verified without access to the recovery prompt, then reconciled into a final item set for nutrition estimation. The framework requires no task-specific fine-tuning. Matched evaluation on common valid-output samples shows that item-level grounding improves mass accuracy across all tested settings and energy accuracy relative to an adapted retrieval baseline, with item-identity precision and recall also improving, while post-recovery visual coverage is assessed separately at inference time without ground-truth annotations.
