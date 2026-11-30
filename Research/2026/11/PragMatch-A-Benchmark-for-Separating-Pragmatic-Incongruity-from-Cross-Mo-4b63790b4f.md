---
title: "PragMatch: A Benchmark for Separating Pragmatic Incongruity from Cross-Modal Mismatch in Vision Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.09772"
tags: ["PragMatch", "讽刺检测", "语用不和谐"]
---

# PragMatch: A Benchmark for Separating Pragmatic Incongruity from Cross-Modal Mismatch in Vision Language Models

发布PragMatch基准3000组图文对，检验视觉语言模型能否区分语用不和谐与图文错配。

[阅读原文](https://arxiv.org/abs/2608.09772)

## 内容

arXiv:2608.09772v2 Announce Type: replace
Abstract: Large Vision-Language Models (LVLMs) have demonstrated strong performance on multimodal benchmarks, yet it remains unclear whether they genuinely reason about relationships between images and text or rely on superficial correlations, known as shortcut learning. This question is particularly important for multimodal sarcasm detection, where successful prediction depends on recognizing pragmatic incongruity rather than treating sarcasm as simple image-text mismatch. We introduce PragMatch, a controlled benchmark of 3,000 image-text pairs derived from MMSD2.0, including original sarcastic examples and constructed literal and hard-negative pairs. Beyond standard accuracy, we evaluate at the relation level, requiring joint correctness across an image's matched conditions, and report AUROC. We identify influential shortcut cues through systematic masking and evaluate their impact through targeted injection experiments. Our results show that LVLM predictions are sensitive to lexical, OCR-derived and stylistic cues, with injected surface signals causing substantial changes in model predictions despite unchanged underlying image-text relationships. Our findings reveal limitations in evaluated LVLMs while PragMatch provides a systematic testbed for evaluating multimodal pragmatic reasoning beyond surface-level image-text alignment.
