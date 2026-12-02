---
title: "DocGallery: Diagnosing Multi-Hop Visual Reasoning in Rich Documents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01118"
tags: ["DocGallery", "多跳推理", "文档理解"]
---

# DocGallery: Diagnosing Multi-Hop Visual Reasoning in Rich Documents

提出DocGallery富文档多跳视觉推理基准，含932题、120份高分辨率文档，18个前沿模型准确率40.2%至88.7%，跳数增加后显著下降。

[阅读原文](https://arxiv.org/abs/2612.01118)

## 内容

arXiv:2612.01118v1 Announce Type: new
Abstract: Multimodal models now obtain near-saturated scores on established document and chart benchmarks, which leaves little room to distinguish frontier systems or to identify where they still fail. We introduce DocGallery, a benchmark for multi-hop visual reasoning in rich documents. It comprises 120 documents rendered from agent-written source code, spanning maps, handwritten records, engineering drawings, and dense tables at a mean resolution of 7,655$\times$6,106 pixels, and 932 questions that each require composing evidence from several regions of a page. Reference answers are computed by programs, and each question comes with its evidence regions and intermediate results. Across 18 frontier models, accuracy ranges from 40.2% to 88.7%. Accuracy declines with the length of the evidence chain, by 9 to 42 points between questions with at most three hops and those with ten or more. The more accurate models also reason more efficiently: the four most accurate models produce 638 to 1,883 output tokens per question on average, whereas three of the five lowest-scoring models produce over 18,000 and exhaust their budget on more than half of the questions. On all questions, tool access removes about a fifth of the errors of Claude Fable 5.2, GPT-6.1 Sol, and Claude Opus 5.5. DocGallery thus leaves clear headroom: no model exceeds 81% on questions with ten or more hops, and fourteen of the 18 models trail the leading model by 14 to 48 points.
