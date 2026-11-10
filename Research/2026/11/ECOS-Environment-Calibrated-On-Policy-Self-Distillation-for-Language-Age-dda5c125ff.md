---
title: "ECOS: Environment-Calibrated On-Policy Self-Distillation for Language Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12232"
tags: ["ECOS", "在线自蒸馏", "ALFWorld"]
---

# ECOS: Environment-Calibrated On-Policy Self-Distillation for Language Agents

ECOS用环境结果校准在线自蒸馏的教师指导权重，3B与7B在未见ALFWorld任务上超GRPO 11.0和7.6点。

[阅读原文](https://arxiv.org/abs/2611.12232)

## 内容

arXiv:2611.12232v1 Announce Type: new
Abstract: On-policy self-distillation lets a language agent act as its own Teacher by conditioning on privileged context such as skills written from its own trajectories. Its guidance, however, is weighted by how much this context shifts token likelihoods rather than by whether it improves behavior, so errors in self-written skills return through later updates. We propose environment-calibrated on-policy self-distillation, which uses environmental outcomes to decide how much to trust the Teacher's current guidance and which self-written skills to reinforce. Command-level advantages, estimated by comparing commands executed at similar observations, scale each Teacher preference and reward reflections and skills whose induced preferences favor higher-advantage commands. Without skills at inference, 3B and 7B agents reach 90.5% and 93.3% macro success on seen ALFWorld tasks and 75.5% and 80.5% success on WebShop. On unseen ALFWorld tasks, they outperform GRPO under the same protocol by 11.0 and 7.6 percentage points, respectively. In an ablation study, supervising only executable commands rather than the Actor's full response raises 3B WebShop success from 52.3% to 75.0%.
