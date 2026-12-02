---
title: "Above the Critical Load: Maximizing Factual Recall in a Saturated Linear Associative Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00075"
tags: ["线性联想记忆", "事实召回", "容量极限"]
---

# Above the Critical Load: Maximizing Factual Recall in a Saturated Linear Associative Memory

分析饱和线性联想记忆，证明超临界负载下按优先级写入可保持召回。

[阅读原文](https://arxiv.org/abs/2612.00075)

## 内容

arXiv:2612.00075v1 Announce Type: cross
Abstract: Large language models generally demonstrate strong factual recall, yet the limits of what a model can recall as the number of competing associations grows remain undiscovered. Recent work has used linear associative models to determine fundamental capacity limits on the storage of input-output associations, but has left open what remains retrievable beyond them. In this work, we study the same linear associative memory model with a shared output vocabulary and characterize both the maximum fraction of associations that a memory of rank at most $m$ can recall below and above the perfect-recall threshold and its optimal accuracy in future queries. First, we show that when the load is $s > 1$ times the perfect-recall threshold, the maximum recall fraction converges to $1/s$, whereas writing all associations at equal strength in a rank-truncated outer-product sum yields vanishing recall. Second, we prove that writing a preselected fraction $0 < r < 1/s$ of the associations yields a recall fraction that converges to $r$ in the full table and an accuracy on future queries approaching the total query probability of selected associations. Lastly, we show that selecting which associations to write according to a prescribed priority order preserves the optimal recall fraction, and that selecting the most frequently queried associations also maximizes accuracy on future queries to first order.
