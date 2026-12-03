---
title: "VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03227"
tags: ["VALIGN", "多语言价值观", "语料立场"]
---

# VALIGN: A Corpus-to-Behavior Framework for Predicting Multilingual LLM Value Responses

提出VALIGN框架，用全语料立场计数预测多语言LLM的价值响应分布。

[阅读原文](https://arxiv.org/abs/2612.03227)

## 内容

arXiv:2612.03227v1 Announce Type: cross
Abstract: Value benchmarks measure outputs but rarely connect them to pretraining evidence. We introduce VALIGN, a framework that estimates question-conditioned corpus stance through full-corpus lexical counting, reservoir sampling, stance judgment, and multilingual pooling. Pairing six BLOOM checkpoints with ROOTS, we show that measured corpus stance predicts model response distributions beyond question text, raising cross-fitted $R^2$ from 0.389 to 0.619, and beyond a consensus prior elicited from three LLMs, adding $\Delta R^2=0.079$ over both. The pooled corpus-response correlation also rises from 0.602 to 0.688 with scale. A controlled Pythia-410M intervention yields a 2.378 log-odds matched difference-in-differences, and reverse balancers flip as predicted. Human, cross-provider, and question-rewrite audits preserve the association. Crossed corpora, however, predict nearly as well as matched corpora, and the two corpora already agree at 0.742, so this pair cannot test source specificity. Corpus stance thus forecasts value-sensitive behavior on retrievable, stance-bearing questions without certifying provenance. Our code and data are publicly available at https://github.com/KongLongGeFDU/VALIGN.
