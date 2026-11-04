---
title: "Explaining Group Recommendations via Counterfactuals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.16882"
tags: ["群组推荐", "反事实解释", "公平性"]
---

# Explaining Group Recommendations via Counterfactuals

形式化群组推荐的反事实解释问题，提出五类算法在解释质量、计算成本与公平性间权衡。

[阅读原文](https://arxiv.org/abs/2601.16882)

## 内容

arXiv:2601.16882v3 Announce Type: replace-cross
Abstract: Group recommender systems help users make collective choices but often lack transparency, leaving group members uncertain about why items are suggested. Existing explanation methods focus on individuals, offering limited support for groups where multiple preferences interact. In this work, we introduce and formalize the problem of finding counterfactual explanations for group recommendations. We introduce a comprehensive set of item- and explanation-level metrics that capture different aspects, such as relevance, popularity, explanation utility, interpretability, and fairness. We design five algorithms that employ techniques such as search-space pruning, greedy selection, early stopping, and incremental refinement to reduce computational cost and the number of recommender calls while producing high-quality explanations. The algorithms consider different trade-offs; for example, some prioritize computational efficiency at the expense of explanation quality, while others focus on improving explanation quality at a higher computational cost. Experiments on real-world datasets analyze these trade-offs in terms of explanation size, computational cost, utility, and fairness.
