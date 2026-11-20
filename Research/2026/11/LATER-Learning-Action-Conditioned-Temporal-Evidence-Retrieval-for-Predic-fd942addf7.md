---
title: "LATER: Learning Action-Conditioned Temporal Evidence Retrieval for Predictive World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25671"
tags: ["LATER", "世界模型", "动作条件"]
---

# LATER: Learning Action-Conditioned Temporal Evidence Retrieval for Predictive World Models

提出LATER动作条件世界模型，分区存储真实转移并按当前动作读出，干扰场景成功率提升。

[阅读原文](https://arxiv.org/abs/2611.25671)

## 内容

arXiv:2611.25671v1 Announce Type: new
Abstract: Early interactions can reveal physical properties that later observations no longer show. These properties can still gov- ern the effects of future actions. Inspired by the distinction between retention and selective readout in working mem- ory and cognitive science, we introduce LATER, an action- conditioned world model built on CF-JEPA. LATER stores completed real transitions in partitioned memories that remain fixed during candidate rollouts. A response bridge queries these memories using the current state and candidate action, while multi-cut auxiliary supervision trains the memory writ- ers. On distracted Two-Stage PushT, LATER raises terminal success from 15.5% to 25.0% over reconstructed CF-JEPA. In a separate comparison across six models and two scratch- training seeds, LATER achieves the lowest mean physical readout error in both clean and distracted views, reducing along-push mean absolute error (MAE) under distractors by 20.2% relative to CF-JEPA. Controlled history interventions show that later predictions depend on earlier physical evi- dence even when query observations and actions are fixed, with larger effects during pushing than waiting.
