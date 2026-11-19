---
title: "Inherited Adapter Experts for Replay-Free Domain-Incremental Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24145"
tags: ["Lamarck", "域增量学习", "adapter专家"]
---

# Inherited Adapter Experts for Replay-Free Domain-Incremental Learning

提出Lamarck，用免训练马氏路由器选专家并强化适配器专家、由前代初始化，在CDDB-Hard上领先十二个基线5.2点。

[阅读原文](https://arxiv.org/abs/2611.24145)

## 内容

arXiv:2611.24145v1 Announce Type: cross
Abstract: Replay-free domain-incremental learning trains a model on the same classes in successive domains without keeping earlier images. Per-domain learners freeze a pre-trained ViT and train an additional expert for each new domain: the small set of parameters and the classification head learned on that domain. Test images carry no domain label, so a router selects one expert for each image. Recent work trains this router. However, a training-free Mahalanobis router costs the analyzed learners under 2.7 points of final accuracy relative to always selecting each image's own-domain expert. The experts, not this router, limit accuracy. Our learner, Lamarck, therefore uses this router and strengthens the experts. Its adapters, small trainable layers that correct every image token after each deep ViT block, add 4.4 points of final accuracy on the deepfake benchmark CDDB-Hard. In addition, each expert is initialized from its predecessor at no extra cost: the domains share their classes, so an image misrouted to a later expert loses less. Against twelve frozen-backbone baselines under one protocol, Lamarck is first on CDDB-Hard by 5.2 points, second on DomainNet and OfficeHome, and highest in mean accuracy.
