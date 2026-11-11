---
title: "Everything in its right place: attention is a radio head"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13146"
tags: ["radio head", "Kuramoto", "注意力机制"]
---

# Everything in its right place: attention is a radio head

提出注意力可由接收器与上下文振荡器同步涌现，用Kuramoto方程闭式导出带锁定与静默两相的注意力层。

[阅读原文](https://arxiv.org/abs/2611.13146)

## 内容

arXiv:2611.13146v1 Announce Type: cross
Abstract: Attention, the core of language models, is a digital calculation over tokens: an exponential selects them, a division normalizes and a positional code sets the order. We show that attention can instead emerge from the synchronization of a receiver with its context tokens. Each past token is an oscillator whose state carries its content and whose frequency drifts with its age. The present token selects them by content, aligning an antenna with its query, and by position, setting the frequency of a receiver with its dial. Solving Kuramoto's problem for this receiver yields an attention layer in closed form with two phases: above a critical coupling set by the context, the receiver locks and its weights normalize; below it, it stays silent and its weights sum to less than one. Trained networks use both phases to select, abstain and count, fail where the theory predicts and keep reading far beyond the training length. Each part of attention finds its place in one device, a radio head: it tunes in to what to hear and when, and stays silent when nothing relevant is on air.
