---
title: "Grounding and Source Dependence: Complementary Alignment Scoring for S2ST Data Filtering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02017"
tags: ["语音翻译", "数据过滤", "对齐评分"]
---

# Grounding and Source Dependence: Complementary Alignment Scoring for S2ST Data Filtering

提出接地与源依赖两个对齐分数过滤语音翻译平行语料，在CVSS-C等上提升ASR-BLEU。

[阅读原文](https://arxiv.org/abs/2612.02017)

## 内容

arXiv:2612.02017v1 Announce Type: new
Abstract: Large-scale mined parallel speech corpora are crucial for end-to-end speech-to-speech translation (S2ST), but frequently contain global mismatches and local omissions that degrade S2ST performance but are not captured by a single utterance-level quality score. We decompose paired-speech alignment into two complementary likelihood-based criteria over discrete target units. The grounding score (GS) measures the likelihood gain from source conditioning over a target-only unit language model, while the source dependence score (SDS) aggregates the lower-tail likelihood change caused by masking local source windows. Separately adapted speech-to-unit models produce continuous, interpretable scores that are standardized and combined for data ranking. Experiments on CVSS-C and SpeechMatrix show improvements over unfiltered training, yielding gains of 1.19 ASR-BLEU on FR-EN and 2.19 ASR-BLEU on DE-EN.
