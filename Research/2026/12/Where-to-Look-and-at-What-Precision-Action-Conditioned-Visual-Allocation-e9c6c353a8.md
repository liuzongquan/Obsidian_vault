---
title: "Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39803"
tags: ["视觉精度分配", "机器人操作", "动作条件"]
---

# Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation

将全局分辨率权衡转为局部视觉配置问题，提出动作-视觉精度匹配的候选选择与预测融合方法。

[阅读原文](https://arxiv.org/abs/2611.39803)

## 内容

arXiv:2611.39803v1 Announce Type: cross
Abstract: Identifying a task-relevant region does not determine the visual precision or additional capacity it requires. We recast the global resolution trade-off as local visual configuration beyond a fixed base observation. With the same local input size, denser sampling preserves finer details but reduces spatial coverage. Maintaining coverage requires more observations. We hold the Base policy and candidate precision levels fixed to examine how visual supplementation and additional capacity affect control. Among the tested configurations, control gains do not increase monotonically with the number of observations, and the preferred capacity varies across tasks. Supplementary value must be evaluated through action outcomes, but encoding all candidates before selection incurs the full processing cost. The number of candidates varies across precision levels, yet all candidates must be compared under a shared budget. We propose action-visual precision matching, which uses the base policy's action and visual context to score candidates before additional encoding. We train this allocation by comparing action errors between supplementary sets. After cardinality correction, location-precision candidates compete in a global Top-K. Only selected local observations are encoded, and Base-aligned visual residuals correct the actions. We combine action predictions from different prefixes of the same ranking through learned multi-capacity fusion, and evaluate the complete system against Base policies with different input resolutions and training budgets on LIBERO and RLBench10.
