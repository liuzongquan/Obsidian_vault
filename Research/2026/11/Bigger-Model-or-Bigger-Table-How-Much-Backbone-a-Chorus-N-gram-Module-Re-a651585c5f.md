---
title: "Bigger Model or Bigger Table? How Much Backbone a Chorus N-gram Module Replaces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34725"
tags: ["Chorus", "N-gram", "模型缩放"]
---

# Bigger Model or Bigger Table? How Much Backbone a Chorus N-gram Module Replaces

研究Chorus N-gram模块可替代多少Transformer骨干，参数替代比最高0.31。

[阅读原文](https://arxiv.org/abs/2611.34725)

## 内容

arXiv:2611.34725v1 Announce Type: new
Abstract: We ask how much of a transformer's backbone the Chorus N-gram module replaces. Chorus adds hashed tables of token bigrams and trigrams to its input and attention. We train models of 16M to 349M parameters on 1.34 billion tokens of Polish printed before 1918 and find the size of a plain model with the same held-out loss. A separate learning-rate search for each kind of model cuts Chorus's gain at 47M by about a third. With tables about as large as the backbone, Chorus then matches a plain model 1.34 times its size at 16M and 1.16 to 1.20 times from 107M to 349M. With these tables, each added parameter replaces at most 0.31 backbone parameters. Chorus trains slower than a plain model of its size and faster than one of the same loss. On a fact quiz the two differ about as much as two seeds of one model. The results rest on one corpus, one 8,000-token vocabulary and a fifth of an epoch.
