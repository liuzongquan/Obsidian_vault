---
title: "Explaining Chess and Go in Natural Language"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23166"
tags: ["棋类解释", "BinProp", "国际象棋"]
---

# Explaining Chess and Go in Natural Language

论文提出自动指标评估棋类解释，并发布免训练BinProp提升LLM解释棋步能力。

[阅读原文](https://arxiv.org/abs/2610.23166)

## 内容

arXiv:2610.23166v1 Announce Type: new
Abstract: Modern chess engines play far beyond human ability, often choosing moves whose underlying ideas are difficult for humans to understand. We propose an automatic metric for evaluating chess explanations, grounded in chess-engine evaluations. Evaluating state-of-the-art language models using this metric, we find that they perform surprisingly poorly, often relying on surface-level board observations rather than robust, transferable chess concepts. We then introduce BinProp, a training-free method that enables these same models to discover reusable chess concepts and use them to explain moves in natural language. BinProp improves explainability for every model tested, nearly tripling the average score compared with direct prompting. Beyond chess, the same method discovers useful concepts in Go, draughts, and shogi without additional tuning.
