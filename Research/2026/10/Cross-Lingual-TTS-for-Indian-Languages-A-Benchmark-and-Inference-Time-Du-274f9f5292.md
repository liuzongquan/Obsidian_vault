---
title: "Cross-Lingual TTS for Indian Languages: A Benchmark and Inference-Time Duration Estimation Strategies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14826"
tags: ["跨语言TTS", "印度语言", "时长估计"]
---

# Cross-Lingual TTS for Indian Languages: A Benchmark and Inference-Time Duration Estimation Strategies

构建英语与九种印度语言跨语言TTS基准，提出推理时语言感知时长估计，改善自然度、可懂度与说话人相似度。

[阅读原文](https://arxiv.org/abs/2610.14826)

## 内容

arXiv:2610.14826v1 Announce Type: cross
Abstract: Recent alignment-free Text-to-Speech (TTS) models achieve high synthesis quality by removing explicit alignment modules and simplifying training. However, they often struggle in cross-lingual scenarios due to differences in character durations across languages, leading to duration mismatch and degraded speech quality. Existing approaches typically address this issue using explicit duration predictors, increasing model complexity. Systematic evaluation of TTS performance for Indian languages in cross-lingual settings remains under-explored due to the lack of standardized evaluation benchmarks. In this work, we construct a cross-lingual evaluation benchmark covering English and nine Indian languages and propose a language-aware inference-time duration estimation strategy for alignment-free TTS that incorporates language-specific duration-per character statistics without retraining or architectural modifications. We further develop heuristic formulations that refine duration estimation based on language-dependent duration variations. Experiments on bilingual and multilingual A-DMA models demonstrate improved speech naturalness, intelligibility, and speaker similarity while reducing duration mismatch.
