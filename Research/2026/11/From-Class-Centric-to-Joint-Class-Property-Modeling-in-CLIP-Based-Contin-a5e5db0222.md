---
title: "From Class-Centric to Joint Class-Property Modeling in CLIP-Based Continual Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36047"
tags: ["STRIDE", "CLIP持续学习", "属性预测"]
---

# From Class-Centric to Joint Class-Property Modeling in CLIP-Based Continual Learning

提出STRIDE，在CLIP持续学习中联合类别分类与属性预测，用可靠性感知交互融合两路互补logits。

[阅读原文](https://arxiv.org/abs/2611.36047)

## 内容

arXiv:2611.36047v1 Announce Type: cross
Abstract: Although CLIP-based continual learning has achieved promising performance, existing methods primarily focus on continual class prediction from inputs, largely overlooking the explicit prediction of properties that characterize objects at different granularities. Such properties provide complementary cues for class discrimination, but exploiting them in continual learning requires reliable property prediction and effective preservation of previously acquired property knowledge as new classes arrive. We propose Separated Training with Reliability-Aware Interaction for Dual Estimation (STRIDE), a framework that jointly performs classification and property prediction in continual learning. STRIDE introduces a property prediction pathway that models object properties from global and local features. Property-derived evidence both refines the representations used for base classification and feeds a separate property-to-class classifier, producing complementary class logits that combine with the base logits for final prediction. To reduce interference between pathway establishment and property-guided classification, STRIDE adopts two-stage learning: Stage A independently establishes the classification and property prediction pathways, while Stage B optimizes property-guided representation enhancement and property-to-class prediction. Extensive experiments across multiple continual learning benchmarks demonstrate that STRIDE achieves superior classification performance while maintaining strong property prediction performance.
