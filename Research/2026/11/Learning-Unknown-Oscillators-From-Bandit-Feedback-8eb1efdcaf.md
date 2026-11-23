---
title: "Learning Unknown Oscillators From Bandit Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27492"
tags: ["振荡器", "半赌博机", "遗憾界"]
---

# Learning Unknown Oscillators From Bandit Feedback

研究未知振荡器驱动的半赌博机，提出带置信集控制的承诺策略并给出遗憾界。

[阅读原文](https://arxiv.org/abs/2611.27492)

## 内容

arXiv:2611.27492v1 Announce Type: cross
Abstract: We study semi-bandits driven by unknown oscillators. Each round, a learner selects two of four reward channels and observes their individual rewards. Frequency errors change future reward rankings and the resulting measurements. We show when committing to one fitted oscillator lets its greedy choices expose prediction errors. Our controller bounds reward loss (regret) over a continuous confidence set and holds the longest block within budget. An online regression policy gathers observations when the check fails. Regret grows at a square-root rate, up to logarithmic factors, across all frequencies and extends to two competing oscillators. On 96 fresh synthetic instances, checked commitment uses 49 fits instead of 1,023, with 1.5% higher mean regret than fitting every round. Matched isolated timings give a 4.69-fold speedup. The confidence sets also certify trajectory regret.
