---
title: "What to Reinforce: Long-Horizon Value-Guided Preference Optimization for Test-Time Adaptation in Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37434"
tags: ["MOVA", "视觉语言导航", "测试时适应"]
---

# What to Reinforce: Long-Horizon Value-Guided Preference Optimization for Test-Time Adaptation in Vision-Language Navigation

提出MOVA多视界价值引导偏好自适应，利用长时程导航价值改进视觉语言导航测试时适应。

[阅读原文](https://arxiv.org/abs/2611.37434)

## 内容

arXiv:2611.37434v1 Announce Type: new
Abstract: Test-time adaptation (TTA) enables Vision-and-Language Navigation (VLN) agents to adapt to unseen environments using navigation experience. However, when supervision only indicates whether a navigation attempt succeeds or fails, it is difficult to determine which intermediate decisions should be reinforced or corrected. Successful trajectories may contain inefficient detours, while failed trajectories may include useful decisions. Existing methods primarily rely on local decision signals or episode-level outcomes, making it difficult to capture the long-horizon consequences of actions. To address this challenge, we propose Multi-Horizon Outcome-Consistent Value Adaptation (MOVA), which learns long-horizon navigation values to guide decision-level preference optimization. Multi-Horizon Value Learning leverages verified navigation experience to construct candidate-level supervision across multiple temporal horizons, enabling discriminative long-horizon value estimation without fine-grained action supervision. Building upon these values, Value-Guided Preference Adaptation evaluates the reliability of learned values and translates terminal feedback into decision-level preferences, enabling evidence-grounded hindsight corrections for successful trajectories and differentiated negative preferences for failed trajectories. Experiments on REVERIE, R2R, and R2R-CE demonstrate consistent improvements in navigation success and path efficiency.
