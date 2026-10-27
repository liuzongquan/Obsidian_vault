---
title: "When Does GEPA Merge Help? A Mechanism-Level Diagnostic"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34027"
tags: ["GEPA", "提示优化"]
---

# When Does GEPA Merge Help? A Mechanism-Level Diagnostic

论文诊断GEPA反思式提示优化中merge算子的跨模型不稳定，九配置扫描显示合理配置下两模型均可受益，提示级静态特征无法预测merge是否被接受。

[阅读原文](https://arxiv.org/abs/2610.34027)

## 内容

arXiv:2610.34027v1 Announce Type: new
Abstract: GEPA is among the strongest reflective prompt optimizers for language-model programs, but its system-aware merge operator is unstable across models: merge improves gpt-4.1-mini on average while degrading Qwen3-8B, an asymmetry noted but left unexplained by the GEPA paper. We investigate this instability across five datasets and two models. Our nine-configuration sweep over merge timing and merge operator shows that merge can improve both models when configured appropriately. This suggests that merge instability is better explained by configuration sensitivity than by an inherent flaw in the merge operator. We then test whether prompt-level features predict GEPA's merge-accept decisions and find that they do not, ruling out static-feature gating. As a proof of concept, a behavior-based probe built from these diagnostics avoids large merge failures in our multi-seed runs by abstaining on high-risk tasks, although it does not consistently outperform NoMerge. Code is available as GEPA-MergeProbe at https://github.com/ChongZZZZ/GEPA\_MERGE .
