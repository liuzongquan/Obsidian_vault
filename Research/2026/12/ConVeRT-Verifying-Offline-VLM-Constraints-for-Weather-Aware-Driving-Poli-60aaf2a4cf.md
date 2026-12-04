---
title: "ConVeRT: Verifying Offline VLM Constraints for Weather-Aware Driving Policy Fine-Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04460"
tags: ["ConVeRT", "VLM约束", "驾驶策略微调"]
---

# ConVeRT: Verifying Offline VLM Constraints for Weather-Aware Driving Policy Fine-Tuning

提出离线用冻结VLM生成场景相关驾驶约束并经规则验证器筛选，再微调CaRL规划器，在CARLA下VLM约束组碰撞更少但速度更慢。

[阅读原文](https://arxiv.org/abs/2612.04460)

## 内容

arXiv:2612.04460v1 Announce Type: cross
Abstract: Vision-language models (VLMs) can reason about driving scenes but are too slow for a control loop, while reinforcement learning (RL) planners run in real time with safety thresholds set by hand. We let a frozen VLM propose scene-dependent driving constraints offline from nuScenes frames and fine-tune an RL planner under them, so that only the planner runs at test time. The VLM selects constraints from a fixed catalog and sets their thresholds, and a rule-based verifier rejects proposals that fall below safety floors, omit a required constraint, are looser in rain or at night than clear-weather limits, or fail a simplified one-second check. We fine-tune the pretrained CaRL planner with PPO-Lagrangian in CARLA, where rain lowers tire friction and darkness limits visibility, and compare the VLM constraints with a hand-written weather table. After reward-only fine-tuning, the planner runs red lights in 38% of episodes in Town05, which was held out during fine-tuning. The constrained groups share a red-light cost and run red lights less often. Constraints from either source reduce collisions relative to CaRL but cost progress, depending on the cap on the Lagrange multipliers; most rate multipliers reach this cap, and the rate budgets are not met. At the lower cap, planners fine-tuned under either source reach similar driving scores, but those under VLM constraints have fewer collisions (pooled over settings and seeds, 0.15 vs. 0.29 per km) and drive more slowly. This advantage does not appear when all six groups are retrained with weather inputs to the actor, so we do not attribute it to the VLM's judgement. Success varied less across seeds with the verifier only in the original higher-cap runs.
