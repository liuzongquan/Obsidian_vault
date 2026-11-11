---
title: "Learning Action Models with Conditional and Quantified Effects via Uncertainty-Guided Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30955"
tags: ["OHCAM", "动作模型学习", "规划"]
---

# Learning Action Models with Conditional and Quantified Effects via Uncertainty-Guided Exploration

提出在线假设驱动方法OHCAM，从有限交互中学习带条件和量化效果的动作模型，并在机器人验证。

[阅读原文](https://arxiv.org/abs/2608.30955)

## 内容

arXiv:2608.30955v2 Announce Type: replace
Abstract: Accurate action models are critical for effective planning. Existing action-model learning methods largely assume simple action representations or become computationally intractable when learning conditional and quantified effects. We present Online Hypothesis-Driven Conditional Action Model Learning (OHCAM), an online approach for learning action models with conditional and quantified effects from limited interactions with the environment. OHCAM maintains a belief over hypothesized action models and actively selects informative actions to reduce uncertainty by maximizing disagreement among competing hypotheses, while being robust to noisy observations. To enable scalability, OHCAM begins with a small set of simple action model hypotheses and expands to more complex conditions only when the current hypotheses become inconsistent with the data. Experiments on six benchmark planning domains demonstrate that OHCAM is sample efficient in learning action models that solve substantially more tasks than baselines, even with observation noise. We validate OHCAM on two tasks using a Kinova Gen3 robot, demonstrating the real-world applicability of our approach.
