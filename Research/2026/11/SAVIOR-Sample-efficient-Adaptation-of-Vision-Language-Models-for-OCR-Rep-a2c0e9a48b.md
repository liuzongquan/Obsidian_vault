---
title: "SAVIOR: Sample-efficient Adaptation of Vision-Language Models for OCR Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27319"
tags: ["SAVIOR", "OCR", "Qwen2.5-VL"]
---

# SAVIOR: Sample-efficient Adaptation of Vision-Language Models for OCR Representation

提出面向金融高风险OCR场景的样本高效数据筛选，微调Qwen2.5-VL词召回达0.93。

[阅读原文](https://arxiv.org/abs/2611.27319)

## 内容

arXiv:2611.27319v1 Announce Type: new
Abstract: Optical Character Recognition (OCR) pipelines and vision-language models exhibit high accuracy on standard OCR and document-understanding benchmarks, yet they systematically underperform on document patterns that are operationally critical in financial workflows. These patterns include vertical or rotated text, logo-embedded vendor names, fine-print regulatory clauses, degraded scans, and complex multi-column layouts. While underrepresented in public datasets, they constitute a substantial portion of real-world failure cases. We introduce SAVIOR, a sample-efficient data curation methodology that targets such high-impact failure scenarios to adapt vision-language models for robust financial OCR. We further propose PaIRS, a structure-aware evaluation metric that measures layout fidelity by comparing pairwise spatial relationships between tokens. Fine-tuning Qwen2.5-VL-Instruct with SAVIOR-Train achieves a word recall of 0.93. When the resulting layout-aware OCR output is used as context for document question answering, it attains an F1 score of 0.89, outperforming both open- and closed-source models such as GPT-4o, Mistral-OCR, PaddleOCR-VL, and DeepSeek-OCR.
