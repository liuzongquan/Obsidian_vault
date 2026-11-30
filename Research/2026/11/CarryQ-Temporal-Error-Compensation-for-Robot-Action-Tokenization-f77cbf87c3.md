---
title: "CarryQ: Temporal Error Compensation for Robot Action Tokenization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35389"
tags: ["CarryQ", "动作Token化", "时序误差补偿"]
---

# CarryQ: Temporal Error Compensation for Robot Action Tokenization

提出带残差反馈的机器人动作分词编码器CarryQ，等预算回放成功率提升8.84至30.67个百分点。

[阅读原文](https://arxiv.org/abs/2611.35389)

## 内容

arXiv:2611.35389v1 Announce Type: cross
Abstract: Accurately reconstructing individual robot actions does not necessarily preserve the motion commanded by their sequence. In fine manipulation, small quantization errors can reinforce across successive movements, producing substantial cumulative discrepancies that pointwise accuracy fails to capture. We investigate this temporal error structure in robot action tokenization and introduce CarryQ, a residual-feedback encoder that enables later token choices to compensate for earlier rounding errors without changing the codebook, decoder, or token budget. Our error decomposition reveals how stronger cross-time cancellation reduces cumulative command error even when pointwise distortion increases. Across scalar, vector-codebook, and native Praxis tokenization, CarryQ improves matched-budget replay success by 8.84 to 30.67 percentage points, with further gains observed across closed-loop robot policies. At 8 bits, mean simulated USB-C and charger insertion success improves from 15.42 percent to 43.33 percent. On a physical robot, completed charger connections increase from 6 percent to 36 percent at 4 bits and from 16 percent to 42 percent at 6 bits. These findings establish temporal error coordination as an important design principle for robot action tokenization, extending beyond the conventional objective of pointwise reconstruction accuracy.
