---
title: "SurfacePrint: Typographic Fingerprints of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35225"
tags: ["SurfacePrint", "AI文本检测", "排版特征"]
---

# SurfacePrint: Typographic Fingerprints of LLMs

提出SurfacePrint，用97个排版特征识别LLM生成文本，17个模型平均AUROC 0.983。

[阅读原文](https://arxiv.org/abs/2611.35225)

## 内容

arXiv:2611.35225v1 Announce Type: cross
Abstract: Detecting AI-generated text from its content becomes harder as language models get better at writing like humans. We show that their outputs still contain distinctive surface-level patterns in punctuation, whitespace, and Markdown formatting. We introduce SurfacePrint, which combines 97 typographic features with a lightweight tree-based classifier. Across 17 LLMs and four domains, it achieves a mean per-generator AUROC of 0.983 without access to the language models and makes predictions in microseconds on a CPU. Cross-model transfer experiments and ablations comparing base and instruction-tuned models show that these formatting patterns are learned during pretraining and strengthened by instruction tuning.
