---
title: "Detecting deletion, insertion, and substitution errors with lattice-based multiple tokenisation confidence estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00912"
tags: ["置信度估计", "错误类型", "格点"]
---

# Detecting deletion, insertion, and substitution errors with lattice-based multiple tokenisation confidence estimation

扩展格点置信度估计，同时预测删除、插入、替换错误并处理多分词。

[阅读原文](https://arxiv.org/abs/2612.00912)

## 内容

arXiv:2612.00912v1 Announce Type: cross
Abstract: In speech recognition, a recent framework for confidence estimation computes the probability of each word, when given the surrounding words. Unlike prior frameworks, this expresses a diversity of time alignments and implicit competing hypotheses, and is computationally stable. This paper proposes to extend this framework to predict the word error type, in addition to the confidence, thereby providing more informative feedback. The probabilities of deletion, insertion, and substitution errors can be computed efficiently from the same numerator lattice that is already used to compute the confidence. This paper also proposes to express the multiple ways that each word can be tokenised by the same tokeniser, which can accommodate for formatting variations in the text hypothesis. The multiple tokenisations are expressed as a compact lexicon graph. Experiments using a multilingual connectionist temporal classification model for confidence estimation show that the proposed extensions perform comparably against existing confusion network approaches, while improving computational stability.
