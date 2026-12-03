---
title: "Keeping More Answers Can Lower Single-Draw Accuracy in Hierarchical Top-p Sampling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03769"
tags: ["top-p采样", "层级采样树", "单次命中率"]
---

# Keeping More Answers Can Lower Single-Draw Accuracy in Hierarchical Top-p Sampling

论文证明层级top-p采样中把答案分组到不同树会改变抽样分布，保留更多答案反而可能降低单次抽取准确率。

[阅读原文](https://arxiv.org/abs/2612.03769)

## 内容

arXiv:2612.03769v1 Announce Type: new
Abstract: In hierarchical top-$p$ sampling, grouping the same $d$ answers into different trees changes the draw distribution. For $p>1-1/d$, peeling off the most probable remaining answer keeps every answer reachable under any tree and minimizes model-expected single-draw accuracy. The threshold is sharp for $d\ge3$. Count potential survivors through the first rank whose weight reaches a fraction $p$ of the remaining mass. At $p=.90$, any menu size qualifies when at most nine answers can survive. In either regime, a tree that drops a survivor beats the chain on one draw but loses on all sufficiently large budgets for a gold answer sampled independently from the model. Averaged equally across the two four-choice benchmarks, the observed gold hit rate favored the controls at one draw and first favored the chain at three.
