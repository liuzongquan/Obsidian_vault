---
title: "Adaptive Pullback: Reweighting Supervision at Penalty Jumps in On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28194"
tags: ["AP-OPD", "策略蒸馏", "惩罚跳变"]
---

# Adaptive Pullback: Reweighting Supervision at Penalty Jumps in On-Policy Distillation

发现在线策略蒸馏中存在惩罚-置信度张力，提出AP-OPD在检测到惩罚跳变时以先前块为参照缩放后续监督系数，在数学推理与代码生成上均有提升。

[阅读原文](https://arxiv.org/abs/2610.28194)

## 内容

arXiv:2610.28194v1 Announce Type: cross
Abstract: On-policy distillation (OPD) supervises student-generated responses using sampled-token student-teacher log-ratios. A positive log-ratio penalizes a token that the student assigns higher probability to than the teacher, but its current value does not distinguish sustained high penalties from abrupt increases along a response. We examine these local changes by comparing consecutive blocks of tokens within the same response. Our diagnostic identifies penalty jumps, abrupt increases in average penalty that persist on held-out tokens. Across these jumps, penalties rise while teacher confidence decreases. We call this pattern penalty-confidence tension. Boundaries into high-penalty blocks do not exhibit comparable confidence changes, showing that local changes provide information beyond the current penalty value. Motivated by this observation, we propose Adaptive Pullback OPD (AP-OPD). At each detected jump, AP-OPD uses the preceding block as a local reference and uniformly scales all supervision coefficients in the following block so that its weighted average penalty matches the preceding block's original mean. This reference determines the scaling factor without an additional strength constant. AP-OPD improves performance on both mathematical reasoning and code generation.
