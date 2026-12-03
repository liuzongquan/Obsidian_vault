---
title: "Scaling Past Memorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03106"
tags: ["记忆化", "前瞻偏差", "模型检查点"]
---

# Scaling Past Memorization

受控实验与160多个checkpoint显示，扩大数据量可减弱记忆化但速度慢，高频主题仍易被记住。

[阅读原文](https://arxiv.org/abs/2612.03106)

## 内容

arXiv:2612.03106v1 Announce Type: new
Abstract: A burgeoning literature highlights that AI models exhibit look-ahead bias when evaluated on tasks involving information prior to their knowledge cutoffs. However, this literature largely examines models developed under a scaling paradigm different from that used for modern models. We explore whether this concern is still relevant under the current model development regime. Using a controlled experiment and an observational study of more than 160 model checkpoints, we find that the answer is nuanced. Specifically, scaling training data size for a fixed model capacity attenuates memorization but does so comparatively slowly such that memorization is not fully diminished even at extreme ratios of data to model capacity. Consequently, content or themes that appear repeatedly---such as macro trends, major events, or headline financial results---are very likely to be memorized by models.
