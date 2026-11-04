---
title: "A Systematic Analysis of the Predictive Power of LM Surprisal in Reading Chinese"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04898"
tags: ["surprisal", "中文阅读", "眼动"]
---

# A Systematic Analysis of the Predictive Power of LM Surprisal in Reading Chinese

用中文Pythia系列模型检验surprisal对中文阅读时间的预测力，发现可预测但随规模变化的趋势因语料而异。

[阅读原文](https://arxiv.org/abs/2610.04898)

## 内容

arXiv:2610.04898v3 Announce Type: replace-cross
Abstract: This study analyzes the predictive power of LM-derived, token-level surprisal on Mandarin Chinese reading times. Using a suite of Chinese-Pythia models (14M--1.4B) trained from scratch with 30B tokens, we examine how well surprisal predicts first fixation duration, gaze duration, and total reading time in three paragraph-level eye-tracking corpora of Mandarin Chinese (GECO-CN, HKP, and MECO). Contrary to previous null findings, our results show that surprisal is predictive of Chinese reading times. However, whether predictive power scales with model size and the amount of training is corpus-specific: bigger models predict reading times better in GECO-CN, whereas inverse scaling emerges in HKP and, at the largest sizes, in MECO. Subsequently, we find that checkpoints whose surprisal remains closer to $n$-gram statistics are better predictors of reading in HKP and MECO, providing one possible explanation for the inverse scaling behavior. All in all, the predictive power of surprisal on Chinese reading time measurements is corpus-specific, which cautions against drawing conclusions about language model scale from a single corpus.
