---
title: "A Definition of Catastrophic Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06219"
tags: ["灾难性表现", "AI对齐", "形式化定义"]
---

# A Definition of Catastrophic Performance

提出灾难性表现的形式定义，用无部署基线与正交轨迹两个参考值刻画AI错位带来的风险。

[阅读原文](https://arxiv.org/abs/2611.06219)

## 内容

arXiv:2611.06219v2 Announce Type: replace
Abstract: A central challenge in AI is specifying objectives that align with human preferences. While existing theoretical results elucidate how misspecification impacts performance, they typically do not distinguish between merely suboptimal and catastrophic outcomes. To enable rigorous analysis of catastrophic risk from AI misalignment, we introduce a formal definition of catastrophic performance. Our definition is based on two reference values. The first, baseline value, captures the value attained if no agent is deployed. The second, orthogonal value, captures the value of a trajectory that is unrelated to human preferences, in a sense we describe. Orthogonal value is typically far worse than baseline value. We interpret these reference values through examples in which past human activity has altered the state of the environment to human benefit. Starting at the resulting state, an AI agent is deployed with the goal of accelerating further progress. Catastrophic performance represents this agent's undoing of benefits afforded by human activity.
