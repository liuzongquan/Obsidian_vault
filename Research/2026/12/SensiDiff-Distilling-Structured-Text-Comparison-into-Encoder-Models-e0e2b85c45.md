---
title: "SensiDiff: Distilling Structured Text Comparison into Encoder Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05725"
tags: ["SensiDiff", "跨语言比较", "蒸馏"]
---

# SensiDiff: Distilling Structured Text Comparison into Encoder Models

将LLM跨语言文本比较与标注能力蒸馏进编码器模型，最佳达到教师86%-96%准确率。

[阅读原文](https://arxiv.org/abs/2612.05725)

## 内容

arXiv:2612.05725v1 Announce Type: new
Abstract: Recent LLMs can compare and annotate different language versions of a text with high accuracy -- our evaluation shows that they can predict a diff-like data structure that visualizes differences between cross-lingual text versions. However, this process is too slow for real-time applications, which motivates distillation into a more efficient architecture. This paper presents a family of encoder models trained on LLM-annotated sentence pairs between English and 42 other languages. We first distill these annotations into the encoder, then fine-tune on in-domain labels. Experiments on two text domains show that this two-stage training improves downstream accuracy and enables cross-lingual transfer. Overall, the best encoder model reaches 86%-96% of the LLM teacher's accuracy. However, transfer between domains remains a challenge for encoder models.
