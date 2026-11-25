---
title: "Does Item Response Theory Generalize Across Languages? Evidence from Cross-Lingual LLM Benchmarks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31261"
tags: ["IRT", "跨语言评测", "项目难度"]
---

# Does Item Response Theory Generalize Across Languages? Evidence from Cross-Lingual LLM Benchmarks

在Multilingual GSM与Global MMLU上按语言拟合1PL/2PL/3PL模型，发现项目难度最稳定，判别度最不稳定，跨语言子集选择需兼顾参数与题目。

[阅读原文](https://arxiv.org/abs/2611.31261)

## 内容

arXiv:2611.31261v1 Announce Type: cross
Abstract: The application of Item Response Theory (IRT) for data selection in benchmarks has mostly been limited to monolingual settings. In this work, we ask: how does IRT generalize when the same benchmark is translated across languages? We conduct experiments on Multilingual GSM and Global MMLU, covering over 100 language models and 11 languages. Fitting 1PL, 2PL, and 3PL IRT models per language, we assess cross-lingual consistency of parameters and whether IRT-filtered subsets preserve model rankings across languages: item difficulty emerges as the most stable parameter followed by guessing and then discrimination. A differential item analysis also shows that lack of stability can be tracked to specific items shifting under translation across languages. Our findings suggest IRT-based selection in multilingual settings must be both parameter-aware and item-aware, validating model choice and screening individual items before assuming cross-lingual generalization.
