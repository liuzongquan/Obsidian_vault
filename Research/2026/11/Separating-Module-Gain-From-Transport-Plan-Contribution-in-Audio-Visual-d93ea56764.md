---
title: "Separating Module Gain From Transport Plan Contribution in Audio-Visual Dynamic Facial Expression Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28120"
tags: ["跨模态路由", "表情识别", "消融"]
---

# Separating Module Gain From Transport Plan Contribution in Audio-Visual Dynamic Facial Expression Recognition

分离跨模态路由模块增益与传输计划贡献，替换计划实验显示增益归因未确立。

[阅读原文](https://arxiv.org/abs/2611.28120)

## 内容

arXiv:2611.28120v1 Announce Type: new
Abstract: A cross-modal routing module can improve over its backbone while its transport plan accounts for no demonstrable part of that improvement. In ABVnet with DFEW, Sinkhorn cross-modal routing (SCR) exceeds the retrained baseline by 0.87 unweighted average recall (UAR) points, a resolved difference, yet sits 0.17 points above an individually trained, parameter-matched pooled variant, an unresolved difference that establishes no equivalence; under the development protocol the comparison with the baseline reverses. Separating the two needs comparisons a module-against-backbone test cannot supply: parameter-matched variants changing only the plan rule, and interventions replacing the plan without retraining. The evaluation covers MMA-DFER and ABVnet on DFEW and MAFW, and MMA-DFER on CREMA-D, with a single training run per configuration and paired fold intervals. ABVnet with DFEW motivated the follow-up after the broader results were available. Replacing the plan everywhere with a uniform one reduces UAR by 0.72, whereas permuting its rows gives an unresolved difference of -0.20 UAR points; permutation is less damaging by 0.51 UAR points, a resolved contrast. Replacing the plan with the product of its own marginals, preserving both marginals and removing only frame-specific mixtures, reduces UAR by 0.70. These reductions concern reliance at inference; attribution of the module gain to the transport plan remains unestablished. Under the 1.5 fold-dependence widening, the baseline gain remains resolved, whereas the replacement reductions and the paired contrast are unresolved.
