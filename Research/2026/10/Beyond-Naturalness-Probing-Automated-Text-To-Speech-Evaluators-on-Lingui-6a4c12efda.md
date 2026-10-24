---
title: "Beyond Naturalness: Probing Automated Text-To-Speech Evaluators on Linguistically Grounded Dimensions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.09930"
tags: ["TTS评测", "MOS预测", "Audio-LLM评判"]
---

# Beyond Naturalness: Probing Automated Text-To-Speech Evaluators on Linguistically Grounded Dimensions

将TTS自然度拆解为10个语言学感知维度并构建860句标注基准，评测发现MOS预测器偏向声学层面，Audio-LLM评判偏向词级错误，均未可靠覆盖全部维度。

[阅读原文](https://arxiv.org/abs/2608.09930)

## 内容

arXiv:2608.09930v2 Announce Type: replace-cross
Abstract: Automated Text-to-Speech (TTS) evaluation methods (Mean Opinion Score (MOS) predictors and Audio Large Language Model (Audio-LLM) judges) are expected to reflect human perception, yet it is unclear how well they capture the distinct aspects of speech that listeners actually perceive. We deconstruct "naturalness" into a linguistically grounded annotation schema spanning 10 distinct perceptual dimensions, and use it to construct the first dimension-level meta-evaluation benchmark for TTS, comprising 860 utterances annotated by trained linguist raters. Results from benchmarking four MOS predictors and four Audio-LLM judges reveal that MOS predictors are more sensitive to acoustic signal-level properties at the prosodic and paralinguistic levels, while Audio-LLM judges show selective, prompt-dependent detection that favors word-level errors and does not generalize across all dimensions. Neither class reliably captures a breadth of linguistically structured, human-perceptible speech errors. Our dataset, annotation schema, and evaluation code are publicly released to support more targeted and interpretable TTS evaluation.
