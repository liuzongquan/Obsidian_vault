---
title: "Is Token Confidence Just Chain Length? A Signal-Processing Audit of Reasoning Traces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36709"
tags: ["思维链置信度", "信号处理", "长度偏差"]
---

# Is Token Confidence Just Chain Length? A Signal-Processing Audit of Reasoning Traces

用信号处理方法审计基于token置信度的思维链筛选，发现该分数主要反映链长度，扣除长度后不含正确性信息。

[阅读原文](https://arxiv.org/abs/2610.36709)

## 内容

arXiv:2610.36709v1 Announce Type: new
Abstract: Reasoning language models answer math problems by writing long chains of thought, and sampling many chains per problem and taking a majority vote raises accuracy at a large cost in generated text. A popular way to cut that cost scores each chain by the model's confidence in each token it writes, where a token is a word or part of a word. The method averages this confidence over a sliding window of 2048 tokens and keeps or stops chains based on the lowest average. We treat the confidence, recorded token by token, as a signal in the sense of audio or radio, and examine the method with standard signal-processing tools such as spectral analysis and statistical tests for detecting a sudden change. We sampled 16 chains for each of 500 problems from two math benchmarks with a small open reasoning model. The windowed-minimum score turns out to measure mostly how long a chain is. Ranking chains by length alone does as well as or better than the confidence score, and once length is accounted for the score carries no information about correctness. Signal processing explains why: the minimum of a longer stretch of a slowly drifting signal is lower by chance alone, and the confidence signal drifts slowly enough that this effect dominates. The spectrum does hold a small signal that length does not explain, since incorrect chains carry more rapid token-to-token fluctuation, but it is too weak to improve the vote. For stopping chains early, neither the sliding average nor a classical change detector beats the simpler choice of sampling fewer chains.
