---
title: "Bigger Model or Bigger Table? How Much Backbone a Chorus N-gram Module Replaces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34725"
tags: ["Chorus", "N-gram表", "参数替代比"]
---

# Bigger Model or Bigger Table? How Much Backbone a Chorus N-gram Module Replaces

在13.4亿波兰语token上训练16M–349M参数模型，量化Chorus N-gram模块可替代的Transformer骨干规模约为三分之一。

[阅读原文](https://arxiv.org/abs/2611.34725)

## 内容

arXiv:2611.34725v2 Announce Type: replace
Abstract: We ask how much of a transformer's backbone the Chorus N-gram module replaces. Chorus adds hashed tables of token bigrams and trigrams to its input and attention. We train models of 16M to 349M parameters, and a plain one of 550M, on 1.34 billion tokens of Polish printed before 1918 and find the size of a plain model with the same held-out loss. A separate learning-rate search for each kind of model cuts Chorus's gain by 34 to 54%. With tables about as large as the backbone, Chorus then matches a plain model 1.34 times its size at 16M and 1.16 to 1.20 times from 107M to 349M. With these tables, each added parameter replaces at most about a third of a backbone parameter, and Chorus trains slower than a plain model of its size and 3 to 11% faster than one of the same loss. With vocabularies of up to 64,000 tokens at one shared learning rate, Chorus gains less from 16M to 107M. The results rest on one corpus and a fifth of an epoch.
