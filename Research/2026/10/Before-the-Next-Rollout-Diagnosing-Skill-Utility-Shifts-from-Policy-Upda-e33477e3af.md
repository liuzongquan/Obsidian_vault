---
title: "Before the Next Rollout: Diagnosing Skill Utility Shifts from Policy Updates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39358"
tags: ["技能演化", "策略更新", "效用诊断"]
---

# Before the Next Rollout: Diagnosing Skill Utility Shifts from Policy Updates

研究策略更新如何改变技能边际效用，提出复用训练rollout的诊断读出以优先演化技能。

[阅读原文](https://arxiv.org/abs/2610.39358)

## 内容

arXiv:2610.39358v1 Announce Type: new
Abstract: Skill-evolution methods typically analyze execution trajectories to guide agent skill refinement. However, policy updates can change the behavioral effects and marginal utility of an unchanged skill. Attribution based on earlier trajectories may therefore no longer reflect the skill's contribution under the updated policy. Moreover, trajectory failures can arise from multiple factors, making individual skill contributions difficult to isolate. We evaluate whether policy-update signals contain predictive information about changes in skill marginal utility. At fixed contexts from pre-update training rollouts, we measure how policy updates change the contrast in token preferences between skill and control conditions. Combining these interaction shifts with advantage estimates yields reward-directed readouts for diagnosing utility changes. The readouts reuse existing training rollouts and require only forward passes for single-step action scoring, without additional post-update rollout evaluation. Our experiments show that policy updates can alter skill marginal utility and that policy-update readouts carry diagnostic information for identifying skills with declining utility. Integrating readout-guided prioritization into skill evolution improves downstream performance while reducing policy and editor token consumption.
