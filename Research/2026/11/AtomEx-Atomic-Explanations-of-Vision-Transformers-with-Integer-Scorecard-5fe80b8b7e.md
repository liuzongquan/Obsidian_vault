---
title: "AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37752"
tags: ["AtomEx", "视觉解释", "整数评分卡"]
---

# AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards

提出AtomEx，用视觉Transformer循环空间组件和整数评分卡解释分类决策。

[阅读原文](https://arxiv.org/abs/2611.37752)

## 内容

arXiv:2611.37752v1 Announce Type: new
Abstract: A visual explanation should make its components understandable and give a simple rule for combining them. Heat maps show where the relevant evidence lies, but not how it combines into a decision. We introduce AtomEx, a method that explains the class decision of a frozen vision transformer using recurring spatial components and an integer scorecard. A component earns points when its area exceeds its threshold, and the image is accepted when the total reaches the required score. AtomEx learns the components from the classifier's own tokens and decisions, without a segmentation model or part annotations. To learn the components, we use a monotone surrogate that reads only their maps, together with total variation on a 56 x 56 lattice, which favors smaller and less fragmented components. The scorecard is then fitted on the frozen components. Across twenty randomly sampled ImageNet classes, these positive-evidence cards achieve 98.4% balanced fidelity to the teacher, versus 98.9% for the surrogate; 58 of 60 cards use four to six components. Two-sided cards can additionally represent evidence against the class. The components often correspond to recognizable parts and localize evidence competitively with most attribution methods, although LeGrad is more precise. AtomEx thus turns a visual explanation into an explicit procedure: identify the components, compare their areas with the thresholds, and add up the points. Project page: https://github.com/gmum/AtomEx.
