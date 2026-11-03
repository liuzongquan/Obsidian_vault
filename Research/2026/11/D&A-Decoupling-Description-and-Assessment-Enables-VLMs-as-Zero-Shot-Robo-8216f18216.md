---
title: "D&A: Decoupling Description and Assessment Enables VLMs as Zero-Shot Robotic Reward Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03622"
tags: ["D&A", "VLM奖励模型", "零样本进度估计"]
---

# D&A: Decoupling Description and Assessment Enables VLMs as Zero-Shot Robotic Reward Models

提出描述与评估解耦的提示式框架D&A，让VLM先描述场景再按显式标准打分，缓解确认偏差并匹配或超越后训练奖励模型。

[阅读原文](https://arxiv.org/abs/2611.03622)

## 内容

arXiv:2611.03622v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs) hold promise for zero-shot video task-progress estimation in robot learning, yet existing frameworks frequently suffer from confirmation bias, hallucinating progress in failed executions due to implicit success assumptions or relative temporal ranking designs. Naive prompting of frontier models collapses into a binary success detector that fails to capture nuanced, non-linear progress and failures. While post-training approaches can mitigate this through explicit training, they demand expensive real-world robotics data and require computationally intensive post-training for every individual base model. To resolve these limitations, we introduce D&A (Describe & Assess): our approach decouples progress estimation into an objective, task-grounded textual description of scene dynamics followed by an assessment phase using explicit rubrics. By compelling the VLM to synthesize an explicit, text-based definition of absolute success before scoring, the framework anchors evaluations to an external, global criterion rather than the video's internal timeline. Empirical results demonstrate that our method calibrates zero-shot estimates and mitigates confirmation bias, providing fine-grained, partial progress metrics that accurately penalize failed executions while correctly interpolating successful runs. Being purely prompt-based, D&A generalizes across tasks, embodiments, and benchmarks---matching or surpassing post-trained reward models---and its reward estimates enable efficient downstream reinforcement learning.
