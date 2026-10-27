---
title: "EnvLunch: The Environment as a Free Lunch for Learning to Interact"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33817"
tags: ["EnvLunch", "无标注预热", "Agent训练"]
---

# EnvLunch: The Environment as a Free Lunch for Learning to Interact

EnvLunch用环境自采样轨迹做无标注预热，下游任务平均超基线9点以上。

[阅读原文](https://arxiv.org/abs/2610.33817)

## 内容

arXiv:2610.33817v1 Announce Type: cross
Abstract: For agentic data analysis, language-model agents often require a large number of annotated tasks to learn how to interact effectively with executable environments (i.e., databases). While high-quality annotated tasks require heavy manual effort, an executable environment already provides rich interaction structure and verifiable outcomes. In this sense, the environment itself offers a free lunch, an additional set of verifiable tasks that require no human annotation. We propose EnvLunch, a warm-up stage that turns this environmental signal into agent training without human-written or model-generated task descriptions, before downstream agentic reinforcement learning. EnvLunch samples valid action trajectories, executes them to obtain final observations, and trains an agent to recover a functionally equivalent trajectory given only its final observation. This label-free warm-up enables the model to outperform the baseline by over 9 points on average across all downstream training budgets, and with few labels, the baseline needs 8 to 32 times as many annotated examples to match the accuracy that the EnvLunch model reaches at its smallest training budget. Letting the environment alone define the task yields a larger gain than having the model write its own tasks over the same environments, and this warm-up also improves fine-tuning on benchmarks beyond data analysis. EnvLunch therefore saves annotated tasks and provides a better starting point for fine-tuning agentic models when such tasks are limited.
