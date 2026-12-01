---
title: "BeliefNav: Deferred-Commitment Beliefs with a Structured Decision Model for Recoverable Vision-and-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38857"
tags: ["BeliefNav", "视觉语言导航", "信念更新"]
---

# BeliefNav: Deferred-Commitment Beliefs with a Structured Decision Model for Recoverable Vision-and-Language Navigation

提出BeliefNav，用冻结导航骨干维护阶段与可能离开路线的联合信念，R2R-CE子集成功率达50.0%。

[阅读原文](https://arxiv.org/abs/2611.38857)

## 内容

arXiv:2611.38857v1 Announce Type: cross
Abstract: An agent can see an instructed doorway before it reaches the correct turn. To keep that observation from prematurely settling instruction progress, BeliefNav maintains a joint belief over the current stage and the viewpoints at which the agent may have left the route, using a frozen navigation-trained backbone. At each viewpoint, a Gaussian mixture preserves disagreement between two assessments of the available waypoints, while a ray-guided comparison can revise their ranking or leave it unresolved. A neutral reference corrects for mass introduced by branching, and an adaptive gate selects viewpoint weights without a tuned cutoff. On the 100-episode R2R-CE subset, BeliefNav reaches 50.0% success and 29.8% SPL, an 18-percentage-point gain over visual reassessment with historical propagation. State-based control raises success by 4 percentage points with VLM logits and 12 with Jev. Within five actions of a deviation, BeliefNav returns to the reference route in 13 of 49 episodes, compared with 4 of 53 for history-based backtracking. The code is available at https://github.com/yuminhhuang/BeliefNav.
