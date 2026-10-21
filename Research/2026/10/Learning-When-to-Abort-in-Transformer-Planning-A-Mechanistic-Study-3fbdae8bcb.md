---
title: "Learning When to Abort in Transformer Planning: A Mechanistic Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25300"
tags: ["Transformer规划", "中止令牌", "机制分析"]
---

# Learning When to Abort in Transformer Planning: A Mechanistic Study

研究Transformer规划中的无效转移检测，证明FFN宽度近最优并提升图、迷宫任务可靠性。

[阅读原文](https://arxiv.org/abs/2610.25300)

## 内容

arXiv:2610.25300v1 Announce Type: cross
Abstract: Planning does not by itself imply the ability to recognise errors, but recognising errors can improve planning capacity. In this paper, we study this phenomenon in Transformer planning. To analyze the inner mechanism, we follow the approach of Wang et al. (2024) and abstract planning as path-finding in graphs. In this setting, we train the model to detect the error of invalid transitions, i.e., after the model generates a next node that is not adjacent with the current node, the model should then generate a special abort token x. For expressiveness, we construct a Transformer with feed-forward width $O(|V|)$ for any fixed graph with node set $V$. It can detect all possible invalid transitions, and select a valid next node if the prefix is valid. We then propose a worst-case lower bound on feed-forward width, which makes the detector's linear width near-optimal up to logarithmic factors. In trained models, we demonstrate that invalid-transition detection increases previous-node attention, and most of the valid--invalid separation locates in the feed-forward network's output. This accords with our theoretical insights. Finally, we use this error detection to improve the model's performance: at inference, generating the abort token x will directly cause an external procedure to discard the attempt and restart from the original prompt. Experiments show that error detection combined with retry improves model's planning reliability on graphs, Countdown, and mazes.
