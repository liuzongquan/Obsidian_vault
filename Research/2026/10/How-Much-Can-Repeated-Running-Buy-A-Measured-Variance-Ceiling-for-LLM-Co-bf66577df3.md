---
title: "How Much Can Repeated Running Buy? A Measured Variance Ceiling for LLM Code Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.00920"
tags: ["LLM评估", "方差上限", "重复运行"]
---

# How Much Can Repeated Running Buy? A Measured Variance Ceiling for LLM Code Evaluation

用16模型99题测量LLM代码评估方差，提出重复运行方差上限，指出重复主要价值在识别而非精度。

[阅读原文](https://arxiv.org/abs/2606.00920)

## 内容

arXiv:2606.00920v2 Announce Type: replace-cross
Abstract: A benchmark score is a measurement whose uncertainty has two sources: an aleatoric component from stochastic decoding and an epistemic component from the finite problem set. Using 16 models on 99 recent LeetCode-style problems with two prompts and five runs each (15,840 judged runs in a fully crossed design), we estimate both components and ask a design question: how much can repeated running buy? First, the pooled-binomial interval that repeated-run protocols invite answers neither question of interest---it is about $2\times$ too narrow for generalisation to new problems and $2\times$ too wide for the fixed problem set---and under correctly clustered intervals, 12 of 15 adjacent leaderboard pairs are statistically unresolved. Second, the variance ceiling $1+\mu\_w/\sigma\_b^2$, the largest factor by which repetition can reduce score variance, has median 1.34 across models (range 1.05--1.71), so repetition can narrow confidence intervals by at most 23% on this benchmark, and by 14% for the median model. Third, once the cost of adding verified problems is priced in, the precision-optimal repeat count is $R^{\*}=\sqrt{\mu\_w c\_p/(\sigma\_b^2 c\_g)}$, and the variance curve is flat around it: on this benchmark the decisive reason to repeat is not precision but identification---two to three runs suffice to estimate the components that the ceiling and the fixed-benchmark interval require. All three are measurements of one benchmark at one decoding temperature, and we state explicitly what they do and do not license.
