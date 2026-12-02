---
title: "Skill Scores Tailored to Application-Specific Preferences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00085"
tags: ["评分指标", "Cohen kappa", "排序评估"]
---

# Skill Scores Tailored to Application-Specific Preferences

分析Cohen kappa等常用评分缺陷，提出对排序分数做非线性校正以获得贴合应用偏好的技能分数。

[阅读原文](https://arxiv.org/abs/2612.00085)

## 内容

arXiv:2612.00085v1 Announce Type: cross
Abstract: The methodology for evaluating algorithms, models, and methods forms the shoulders on which many scientific communities stand, particularly those of computer vision and pattern recognition. Countless scores (also known as metrics) have been proposed in the literature. Yet, they are often chosen arbitrarily or by imitation, without sufficient knowledge about what conclusions one can safely draw from them. In this work, we focus on scores that enable three often necessary things. (i) To compare performances and determine which is worse than or equivalent to another, and thus to establish rankings. (ii) To have a crystal-clear understanding of the application-specific preferences corresponding to these established rankings. (iii) To interpret the value taken by the score as the skill relative to some given set of performances considered as trivially achievable, e.g., by pure chance or through baseline solutions. We start by adopting a framework derived from the foundations of performance-based ranking. Based on it, we conduct a critical analysis of common scores, namely Cohen's kappa and its weighted variants. For classification, these scores are often presented as skill scores obtained by applying a linear correction to the accuracy to subtract the component attributable to chance. We demonstrate that this view is incorrect and also that the weighted kappas have many drawbacks. Next, we propose a new and generic approach for applying a nonlinear correction to ranking scores (recently introduced families of scores that can be defined for any task and that are known to lead to meaningful rankings), to obtain skill scores tailored to application-specific preferences. Our approach is generic in the sense that it can be applied to any task. In the specific case of two-class classification, our skill scores form a two-dimensional continuum that can be mapped on a graphical tool called tile.
