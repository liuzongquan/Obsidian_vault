---
title: "Modeling Discourse Profiles in Climate Misinformation Discourse"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 64
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24489"
tags: ["气候错误信息", "话语画像", "TikTok"]
---

# Modeling Discourse Profiles in Climate Misinformation Discourse

基于TikTok气候话语数据聚类构造修辞话语画像，并以晚融合方式提升细粒度气候错误信息分类效果。

[阅读原文](https://arxiv.org/abs/2610.24489)

## 内容

arXiv:2610.24489v1 Announce Type: new
Abstract: Prior work on climate misinformation detection typically classifies individual comments or claims using text alone. This framing overlooks a key property of online climate discourse: misinformation is often produced, reinforced, and sustained through recurring rhetorical patterns that reappear across comments and threads. Using a large-scale TikTok climate discourse dataset, we construct discourse profiles by clustering climate-related comments into recurring rhetorical patterns. We then incorporate these profiles into fine-grained climate misinformation classifiers using a late-fusion architecture. Under video-disjoint evaluation across three training seeds, discourse-profile-aware models significantly improve macro-F1 over text-only baselines for bag-of-words, TF-IDF, and MPNet representations. RoBERTa-large exhibits a positive mean improvement but substantially greater variability, and the difference is not statistically significant. Beyond classification, our results show discourse profiles shape misinformation reception and propagation. Discourse-profile-conditioned language model agents exhibit misinformation acceptance patterns aligned with profile-level misinformation prevalence in ClimateDisc, and the relationship between misinformation prevalence and engagement persistence differs across dominant discourse profiles.
