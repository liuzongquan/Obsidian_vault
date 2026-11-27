---
title: "Evaluating Ukrainian Grammatical Competence in Language Models: Probability Versus Prompting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34016"
tags: ["乌克兰语", "最小对", "指令微调"]
---

# Evaluating Ukrainian Grammatical Competence in Language Models: Probability Versus Prompting

论文构建1444组乌克兰语最小对，用概率与提示两种方式评测19个模型，发现词格错误显著。

[阅读原文](https://arxiv.org/abs/2611.34016)

## 内容

arXiv:2611.34016v1 Announce Type: cross
Abstract: Organisations deploying large language models in Ukrainian-language information systems need to know whether a model produces normative Ukrainian. This paper establishes a protocol for measuring that reliably and applies it to 19 models. The instrument is a released set of 1,444 Ukrainian minimal pairs covering the vocative case, numeral-noun and adjective agreement, verb government and calques from russian, with subject-verb agreement as a control; a quarter of the set was checked against the answer key in two independent native-speaker ratings, which agreed at Cohen's $\kappa$ = 0.963. Every pair is scored twice: by comparing the probabilities a model assigns to the two sentences, and by asking the model directly, with the sentences presented in both orders so that answer-position effects are measured instead of being absorbed into the score. Three results follow. Order consistency (the share of pairs answered identically when the sentences are exchanged) falls below 0.05 for ten of the nineteen models, and what separates the usable models is instruction tuning, not scale. The vocative case is systematically inverted: 0.153 accuracy against 0.951 on the control, with models preferring the non-normative nominative form of address. Ukrainian adaptation substantially reduces this deficit, measured against the exact checkpoints two adapted models were trained from.
