---
title: "Look Beyond the Question: Preserve-Focus-Fuse for Whole-Slide Image Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29431"
tags: ["BEYONDPATH", "全切片图像QA", "WSI-Bench"]
---

# Look Beyond the Question: Preserve-Focus-Fuse for Whole-Slide Image Question Answering

提出保留-聚焦-融合框架BEYONDPATH用于全切片图像问答，WSI-Bench Avg-9达0.769并领先八项报告生成指标。

[阅读原文](https://arxiv.org/abs/2610.29431)

## 内容

arXiv:2610.29431v2 Announce Type: replace
Abstract: A question about a whole-slide image rarely names every morphological finding needed to answer it. Question-guided patch selection can therefore overlook supporting morphology, while slide-level compression can dilute focal evidence. Inspired by how pathologists combine broad slide review, question-directed examination, and integration of their findings, we introduce BEYONDPATH, a Preserve-Focus-Fuse framework for whole-slide image question answering. Preserve learns a question-agnostic Morphology Bank through answer supervision across multiple questions about each training slide. Focus retrieves questionspecific evidence from all foreground patches, including regions outside the Bank. Fuse integrates the preserved morphology at the retrieved evidence positions through Morphology-on-Visual-Evidence Fusion, producing a fixed 96-token visual prefix. On WSI-Bench, BEYONDPATH achieves an Avg-9 of 0.769 and leads all eight reported report-generation metrics using the same checkpoint. It also achieves 0.639 zero-shot overall accuracy on SlideBench-BCNB. Controlled ablations show complementary benefits from morphology preservation and question-directed retrieval, and support cross-question supervision and fusion at the evidence positions. These results support looking beyond the question's explicit cues: preserving broader slide morphology while retaining the ability to seek evidence for each question.
