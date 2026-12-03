---
title: "Detecting Abliteration as a Projection of the Base Weights"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02704"
tags: ["abliteration", "权重投影", "模型审计"]
---

# Detecting Abliteration as a Projection of the Base Weights

提出基于权重投影残差的统计量，在72个公开衍生模型中分离出全部14个abliteration模型。

[阅读原文](https://arxiv.org/abs/2612.02704)

## 内容

arXiv:2612.02704v1 Announce Type: new
Abstract: Abliteration is a cheap and common way to remove refusal behavior from open-weight language models. Since it removes parts of the weight matrix by projection, the difference in base and abliterated weights is a projection of the base weights. Thus, we propose a statistic that detects abliteration by measuring how far this difference is from a projection of the base weights. Evaluated on 72 labeled public derivatives of five base models, it separates all 14 abliterations from all 58 other models, given the base model's weights. The statistic is computed per matrix, so it applies to edits that use a different direction in each layer. On controlled edits of real weights, it also remains effective when several directions are removed, and it detects an abliteration followed by fine-tuning unless the added change is more than about three times the size of the edit.
