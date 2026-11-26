---
title: "Explaining Chess and Go with Discovered Motifs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23166"
tags: ["BinProp", "棋类解释", "motif"]
---

# Explaining Chess and Go with Discovered Motifs

提出免训练方法BinProp，让语言模型发现可复用的棋类概念来解释走子，motif泛化分近三倍。

[阅读原文](https://arxiv.org/abs/2610.23166)

## 内容

arXiv:2610.23166v2 Announce Type: replace-cross
Abstract: Modern chess engines play far beyond human ability, often choosing moves whose underlying ideas are difficult for humans to understand. We propose an automatic metric for chess explanations based on how well the motifs they describe generalize to new positions. Evaluating state-of-the-art language models using this metric, we find that they perform surprisingly poorly, often relying on surface-level board observations rather than robust, transferable chess concepts. We then introduce BinProp, a training-free method that enables these same models to discover reusable chess concepts and use them to explain moves in natural language. BinProp improves motif generalization for every model tested, nearly tripling the average score compared with direct prompting. Beyond chess, the same method discovers useful concepts in Go, draughts, and shogi without additional tuning.
