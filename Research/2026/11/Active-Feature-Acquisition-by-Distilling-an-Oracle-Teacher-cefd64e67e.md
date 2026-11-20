---
title: "Active Feature Acquisition by Distilling an Oracle Teacher"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26598"
tags: ["OracleImitator", "主动特征获取", "软目标模仿"]
---

# Active Feature Acquisition by Distilling an Oracle Teacher

将显式oracle教师的最优特征排序蒸馏为部署策略，以不足四分之一成本回收90%精度增益。

[阅读原文](https://arxiv.org/abs/2611.26598)

## 内容

arXiv:2611.26598v1 Announce Type: cross
Abstract: Acquiring every feature of an instance is often costly: a measurement can carry a monetary price, a time delay, or a privacy cost. Active Feature Acquisition (AFA) addresses this by learning a policy that decides, per instance, which features to acquire under a budget. Existing AFA methods train this policy by optimizing a self-constructed utility target rather than distilling an explicit teacher. We construct this teacher explicitly. At training time the label and the unobserved feature values are available, and together they determine the teacher in closed form: an oracle that ranks every candidate by its effect on the downstream predictor's error. OracleImitator distills this ranking into a deployable policy by soft-target imitation. Across multimodal medical diagnosis and the AFABench benchmark, OracleImitator matches or outperforms existing AFA methods across the budget range, recovering 90% of the attainable accuracy gain at under a quarter of the acquisition cost. Because the teacher is an explicit algorithmic object rather than an implicit optimization target, we can also measure directly how much of its ranking is recoverable by a policy restricted to what is visible at deployment.
