---
title: "Rebalance to Retrieve: Closed-Loop Semantic Supplementation for Image-Text Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04324"
tags: ["CLoSS", "图文匹配", "语义覆盖"]
---

# Rebalance to Retrieve: Closed-Loop Semantic Supplementation for Image-Text Matching

提出语义覆盖平衡估计与闭环补充控制器，改善图文匹配。

[阅读原文](https://arxiv.org/abs/2612.04324)

## 内容

arXiv:2612.04324v1 Announce Type: cross
Abstract: Image-text matching compares two representations tacitly assumed to describe the same content at comparable granularity. They usually do not: a caption names a handful of concepts while its image affords many more, or the reverse. We formalise this as semantic coverage imbalance and make it measurable. Our Coverage-Balance Estimator projects both modalities onto one shared dictionary of dynamic semantic atoms and combines a mass gap with a content gap. We instantiate the balance estimator using a lever-inspired formulation in which own-side salience supplies the arm and cross-modal support supplies the force, yielding a statistic that is provably symmetric, approximately scale-invariant, exactly invariant to token duplication, and equal to one only when the two coverage profiles coincide, a property that scalar capacity gaps lack. We then close the loop: a bounded guarded controller supplements the deficient modality from a train-only evidence bank, with proofs of finite termination, monotone descent, coverage-cap feasibility, mass conservation and candidate independence, so supplementation remains candidate-independent and preserves single-pass encoding. Blind human annotation validates the estimator (three-way macro-F1 0.72 vs 0.61 for the strongest learned alternative). CLoSS improves rSum by 6.2/6.1/8.7 on Flickr30K/MSCOCO-1K/MSCOCO-5K over a re-trained matched D2S-VSE baseline, consistent across all five seeds, adds 3.7 points on SugarCrepe, and by design leaves balanced pairs untouched.
