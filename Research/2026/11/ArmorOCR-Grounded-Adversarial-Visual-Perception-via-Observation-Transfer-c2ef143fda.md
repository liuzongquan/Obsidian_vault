---
title: "ArmorOCR: Grounded Adversarial Visual Perception via Observation-Transferred Self-Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.20122"
tags: ["ArmorOCR", "AdvSpot", "对抗OCR"]
---

# ArmorOCR: Grounded Adversarial Visual Perception via Observation-Transferred Self-Distillation

构建区域级对抗OCR基准AdvSpot（390图/13类），并提出ArmorOCR，以自蒸馏和GRPO提升对抗文本定位识别。

[阅读原文](https://arxiv.org/abs/2608.20122)

## 内容

arXiv:2608.20122v2 Announce Type: replace
Abstract: Large multimodal models (LMMs) have demonstrated strong OCR recognition capabilities, yet remain vulnerable to adversarial visual text that is readable to humans but challenging for models to localize and recognize. Existing OCR benchmarks mainly focus on natural or document-style text, while adversarial OCR evaluations remain limited in scale, task coverage, or region-aware evaluation. In this paper, we formulate adversarial OCR as a \textbf{grounded OCR perception} task and introduce \textbf{AdvSpot}, the first benchmark for grounded adversarial OCR evaluation. AdvSpot comprises 390 images with region-level annotations, spanning 5 primary categories and 13 fine-grained adversarial OCR types. To address this challenge, we propose \textbf{ArmorOCR}, a two-stage training framework for robust adversarial OCR perception. ArmorOCR first acquires missing adversarial OCR perception from privileged transformed observations through On-Policy Self-Distillation (OPSD), and then refines grounded OCR perception through Group Relative Policy Optimization (GRPO) with task-conditioned rewards for localization, recognition, full spotting, and visual question answering (VQA). Experiments on our AdvSpot, other adversarial OCR benchmarks, and general OCR benchmarks demonstrate that ArmorOCR consistently improves adversarial OCR perception while preserving competitive general OCR capability.
