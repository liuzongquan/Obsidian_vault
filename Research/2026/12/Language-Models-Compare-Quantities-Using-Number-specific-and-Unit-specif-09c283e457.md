---
title: "Language Models Compare Quantities Using Number-specific and Unit-specific Heuristics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03982"
tags: ["数量比较", "单位启发式", "LM偏差"]
---

# Language Models Compare Quantities Using Number-specific and Unit-specific Heuristics

研究LM比较带单位量值的方式，发现边界附近准确率下降，行为更像数字与单位启发式叠加。

[阅读原文](https://arxiv.org/abs/2606.03982)

## 内容

arXiv:2606.03982v3 Announce Type: replace
Abstract: Quantities with measurement units, such as 110 cm and 1.2 m, require language models (LMs) to combine a numeral with a symbolic unit scale. Here, we study how LMs compare such quantities in controlled settings spanning several unit systems. We find that accuracy degrades near the comparison boundary, where small changes in value determine the correct answer. The resulting errors are systematic: partial comparison cues derived separately from numerals and unit scales outperform alternative explanations in predicting LM preferences with linear surrogates and steering LM outputs through causal interventions. The results suggest that LM behavior is better explained by a bag of heuristics account over numeral and unit-scale cues than by an account based solely on first converting both expressions into shared-scale representations.
