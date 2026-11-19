---
title: "Distill What You Trust: Reliability-Aware Multi-Teacher On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.23697"
tags: ["TrustMOPD", "多教师蒸馏", "可靠性加权"]
---

# Distill What You Trust: Reliability-Aware Multi-Teacher On-Policy Distillation

TrustMOPD用教师相对参考模型的偏好位移衡量逐token可靠性，实现无标签多教师在线蒸馏，接近基于领域标签的方法。

[阅读原文](https://arxiv.org/abs/2609.23697)

## 内容

arXiv:2609.23697v4 Announce Type: replace
Abstract: Multi-teacher on-policy distillation allows a student to learn from complementary specialists on its own trajectories. Domain-routed approaches, however, select one teacher per example and keep it fixed throughout the response. This design both depends on domain labels that mixed training corpora often lack and cannot adapt teacher selection when the expertise required changes within a trajectory. We observe that each specialist deviates more from a shared reference on in-domain prompts than on out-of-domain prompts, on average. Based on this observation, we propose \textbf{TrustMOPD}, which replaces example-level teacher selection with label-free, token-level supervision allocation. At each student-generated prefix, TrustMOPD measures this displacement in next-token preferences, calibrates its magnitude across teachers, and uses the resulting scores as proxies for local reliability to weight teacher-specific distillation losses. Evaluated across mathematics, code, and instruction following, TrustMOPD closes 91.5\% and 98.0\% of the overall-score gap between the initial student and oracle-routed teachers when trained on \textsc{SingleCap} and \textsc{MultiCap}, respectively, compared with 54.4\% and 54.5\% for the strongest label-free baseline in each setting. On \textsc{SingleCap}, it approaches label-based MOPD without using domain labels. Our code is available at https://github.com/sunjie279/TrustMOPD-.
