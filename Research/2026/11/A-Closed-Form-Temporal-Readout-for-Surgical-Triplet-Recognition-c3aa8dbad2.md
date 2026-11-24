---
title: "A Closed-Form Temporal Readout for Surgical Triplet Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28240"
tags: ["STRIDE", "手术三元组", "时序读出"]
---

# A Closed-Form Temporal Readout for Surgical Triplet Recognition

提出闭式岭回归时序读出STRIDE，为手术三元组识别增加时序上下文并减少误报。

[阅读原文](https://arxiv.org/abs/2611.28240)

## 内容

arXiv:2611.28240v1 Announce Type: cross
Abstract: Surgical triplet recognition requires identifying which instrument performs which action on which anatomical target, and following these interactions as they unfold over time. The task is challenging because several triplets can occur at once, their components span very different durations, and the evidence for an interaction is rarely complete in a single frame. We introduce STRIDE, a post-hoc temporal readout that adds temporal context to any trained recogniser. It averages the recogniser's features and logits over a few fixed temporal windows and combines them with the current frame through ridge regression, solved in closed form on a CPU. Applied as a plug-and-play readout to nine existing methods, STRIDE improves $AP\_{IVT}$ in 24 of 27 method-dataset pairs, by up to 7.4 points. Moreover, we propose a simple pipeline consisting of an adapted foundation vision encoder with a linear classifier and STRIDE. Across thirteen encoders, STRIDE improves 37 of 39 encoder-dataset pairs by up to 7.2 points. STRIDE reduces false alarms by 41%, at the cost of a slower response at interaction boundaries. Code will be made publicly available upon acceptance.
