---
title: "Thompson-Sampled Curriculum for GRPO: Improving the Accuracy-Rollout Efficiency Frontier"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39369"
tags: ["TSC", "GRPO", "课程采样"]
---

# Thompson-Sampled Curriculum for GRPO: Improving the Accuracy-Rollout Efficiency Frontier

提出Thompson采样课程TSC，在GRPO生成前预测高方差提示，数学任务训练增益约增32%并去除55%至96%零方差组。

[阅读原文](https://arxiv.org/abs/2611.39369)

## 内容

arXiv:2611.39369v1 Announce Type: cross
Abstract: Group Relative Policy Optimization (GRPO) learns from a prompt only when the answers sampled for it receive different rewards. On standard math datasets, about half of the generated answers (rollouts) fall in groups whose rewards are all equal, called zero-variance groups, and the compute spent on them produces no gradient. Existing remedies trade accuracy against cost. Filtering the pool once before training cannot follow the model as it learns, and discarding zero-variance groups after generation, as in DAPO, pays for the rollouts it discards. To avoid this waste, we develop and evaluate the Thompson-sampled curriculum (TSC). Before generation, TSC predicts the prompts that will produce varied rewards, and it updates this prediction during training. We map the frontier of accuracy against training efficiency on a math task for TSC and uniform sampling across batch configurations and rollout budgets, with the learning rate tuned for each method. TSC increases the accuracy gain from training by about 32% while removing 55-96% of the zero-variance groups, without generating extra rollouts. Uniform sampling stops improving as the budget grows, while TSC keeps improving, so TSC is the more efficient method when the target accuracy is high. DAPO needs about twice as many rollouts as TSC to reach the same accuracy. Selecting prompts once before training recovers half to two thirds of the gain of TSC. We also study whether TSC generalizes beyond math. On a code generation task where a program is rewarded only if it passes all unit tests, TSC increases the accuracy gain from training by about 28%. It also reaches the best held-out accuracy of uniform sampling with 63% of the rollouts. On a research agent task with graded rewards, TSC reaches the final score of uniform sampling with fewer than half of the rollouts.
