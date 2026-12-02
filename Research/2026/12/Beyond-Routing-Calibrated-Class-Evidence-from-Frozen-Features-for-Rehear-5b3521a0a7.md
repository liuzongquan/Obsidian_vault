---
title: "Beyond Routing: Calibrated Class Evidence from Frozen Features for Rehearsal-Free Domain-Incremental Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00925"
tags: ["CaRe", "域增量学习", "免回放"]
---

# Beyond Routing: Calibrated Class Evidence from Frozen Features for Rehearsal-Free Domain-Incremental Learning

提出CaRe，用路由已算出的冻结特征训练域-类分类器校准各模块权重，免回放域增量学习平均提升3.2点。

[阅读原文](https://arxiv.org/abs/2612.00925)

## 内容

arXiv:2612.00925v1 Announce Type: new
Abstract: We study module-based methods for rehearsal-free domain-incremental learning (DIL) that freeze a pre-trained backbone and learn domain-conditioned prompt modules. To route an image to a module, a selector uses features from a query encoder (QE), the same frozen backbone evaluated without prompts. Only the selected module predicts the class: select-then-read. Across four such methods and three benchmarks, most errors occur after correct routing in eleven of twelve settings. A linear classifier over (domain, class) pairs, trained from stored class statistics of QE features, correctly classifies 20-71% of the images these methods misclassify. Thus, the QE feature already computed for routing can also support class prediction. We propose CaRe (Calibrated Readout) and its lightweight variant, CaRe-L. CaRe uses this classifier, the observer, to weight modules by domain and multiplies their mixture by the observer's class posterior. Temperatures fitted on newest-domain validation images set the weight of this class evidence. Without module retraining, CaRe improves mean final accuracy in all twelve settings, by 3.2 points on average over each method's own readout and 2.2 over the observer alone. The single-module CaRe-L stays within 0.3 points of CaRe across these settings while retaining select-then-read's two-encoder-pass budget. On the held-out CORe50 benchmark, CaRe improves final accuracy on unseen sessions in all twenty runs. On trained sessions, five-seed mean accuracy changes by -0.4 to +0.3 points.
