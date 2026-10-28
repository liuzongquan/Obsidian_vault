---
title: "Word-Class and Construction-Like Structure Emerges in Neural Successor Representations Trained on Natural Language"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.24585"
tags: ["后继表示", "词类结构", "句法构式"]
---

# Word-Class and Construction-Like Structure Emerges in Neural Successor Representations Trained on Natural Language

在WikiText-103上训练预测后继表示的网络，发现无监督聚类可恢复词类，并出现跨类别的构式式结构。

[阅读原文](https://arxiv.org/abs/2605.24585)

## 内容

arXiv:2605.24585v4 Announce Type: replace
Abstract: Neural language models are typically trained on next-token prediction, although linguistic structure spans multiple temporal scales. Successor representations (SRs) make this horizon explicit by encoding discounted distributions over future states. Here, we ask whether such predictive representations can recover not only word classes, but also finer functional and construction-like structure from natural language. A residual network trained on WikiText-103 predicts SR distributions at three horizons without part-of-speech supervision. At the shortest horizon, unsupervised clustering robustly recovers nouns, verbs, and adjectives, while directed inter-cluster transitions reproduce familiar syntactic asymmetries. At finer resolutions and across 13 part-of-speech categories, the same geometry reveals semantic-functional groupings that cross category boundaries and directed relations tracing candidate date, measurement, and title-name constructions. Part-of-speech agreement declines as the predictive horizon lengthens. These results suggest that word classes are coarse regions within a richer predictive geometry in which categorical and construction-like linguistic structure emerge from future-word distributions.
