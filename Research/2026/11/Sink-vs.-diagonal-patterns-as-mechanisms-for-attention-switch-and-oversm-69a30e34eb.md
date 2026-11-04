---
title: "Sink vs. diagonal patterns as mechanisms for attention switch and oversmoothing prevention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08453"
tags: ["注意力汇", "过平滑", "对角模式"]
---

# Sink vs. diagonal patterns as mechanisms for attention switch and oversmoothing prevention

分析注意力汇与对角模式作为注意力切换和抗过平滑机制，证明硬注意力切换与汇等价并比较表示代价。

[阅读原文](https://arxiv.org/abs/2605.08453)

## 内容

arXiv:2605.08453v2 Announce Type: replace-cross
Abstract: This paper studies the role of sinks and diagonal patterns as attention switch and anti-oversmoothing mechanisms. We analyze geometric conditions under which sinks can be represented, showing a necessary alignment between the embedding of the sink and all other embeddings. Next, we refine the current understanding of the role of sinks in oversmoothing prevention: we specify the conditions under which dense attention is expected to smooth more than sparse attention, and empirically verify that such conditions are often satisfied in practice. We further prove an equivalence between sinks and hard attention switch, in which the output of the attention is identically 0. Finally, we relax the hard attention switch by allowing token self-communication: we provide a quantitative comparison of the costs of representing sinks vs.\ diagonal patterns, showing why sinks are favored in pretrained transformers. The introduction and analysis of diagonal patterns and the generalization of the attention switch close the gap between what oversmoothing prevention requires and what sinks provide, while also establishing when and why attention layers act like MLPs if token communication is not necessary.
