---
title: "Counterfactual Profile Perturbations for Recommendation Explanations: A Reproducibility Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36208"
tags: ["LXR", "反事实解释", "推荐系统"]
---

# Counterfactual Profile Perturbations for Recommendation Explanations: A Reproducibility Study

可复现研究扩展LXR反事实推荐解释，比较流行度与隐因子基线并分析物品热度影响。

[阅读原文](https://arxiv.org/abs/2610.36208)

## 内容

arXiv:2610.36208v1 Announce Type: cross
Abstract: This reproducibility paper explores the counterfactual explanation technique known as Learning to eXplain Recommendations (LXR). Prior work has shown that LXR can reliably identify perturbations that, if applied to a user's profile, cause the user's top ranked item to no longer be recommended, thereby explaining the item's recommendation as a function of the user's rating choices. In this paper, we extend this work in multiple ways. We expand the scope of the original LXR study to look at explanations for items other than the most highly recommended item, finding that LXR is also effective at this version of the task. We consider alternate baselines for LXR, including item popularity and latent factor similarity, and we see that for some tasks these alternatives work surprisingly well. We also examine the impact of item popularity, finding that LXR offers better explanation quality (shorter perturbations) when less popular items are being explained. Finally, we conduct a brute-force exploration of a subset of the perturbation space in order to estimate a lower bound for optimal perturbation size against which LXR and other such methods can be compared.
