---
title: "Transferrable Surrogates in Expressive Neural Architecture Search Spaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.12971"
tags: ["代理模型", "NAS", "文法搜索空间"]
---

# Transferrable Surrogates in Expressive Neural Architecture Search Spaces

在基于文法的表达性NAS空间中验证代理模型可跨数据集预测架构性能，并可用于过滤差架构或直接作为搜索目标。

[阅读原文](https://arxiv.org/abs/2504.12971)

## 内容

arXiv:2504.12971v4 Announce Type: replace-cross
Abstract: Neural architecture search (NAS) faces a challenge in balancing the exploration of expressive, broad search spaces that enable architectural innovation with the need for efficient evaluation of architectures to effectively search such spaces. We investigate surrogate model training for improving search in highly expressive NAS search spaces based on context-free grammars. We show that i) surrogate models trained either using zero-cost-proxy metrics and neural graph features (GRAF) or by fine-tuning an off-the-shelf LM have high predictive power for the performance of architectures both within and across datasets, ii) these surrogates can be used to filter out bad architectures when searching on novel datasets, thereby significantly speeding up search and achieving better final performances, and iii) the surrogates can be further used directly as the search objective for huge speed-ups.
