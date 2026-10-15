---
title: "Cowork-Gym: Synthesizing Interactive Work Environments at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17670"
tags: ["Cowork-Gym", "协作环境", "Qwen后训练"]
---

# Cowork-Gym: Synthesizing Interactive Work Environments at Scale

提出Cowork-Gym合成框架，通过构建-执行-修订循环生成6.49万环境，后训练的9B/27B/35B模型平均提升8.7/6.4/4.1分。

[阅读原文](https://arxiv.org/abs/2610.17670)

## 内容

arXiv:2610.17670v1 Announce Type: new
Abstract: Cowork agents navigate dependencies across tools and files while adapting to changing user requirements and edits to shared workspaces. Scaling such environments requires maintaining consistency among task objectives, executable resources, user behavior, and success criteria. We introduce Cowork-Gym, a framework that synthesizes Cowork environments through a build-execute-revise loop that uses execution evidence and review feedback to validate and repair generated environments. To capture realistic Cowork dynamics, a stateful user simulator responds to the agent's actions through dialogue and direct edits to the shared workspace. We synthesize 64.9K environments across 14 application scenarios and use them to post-train 9B, 27B, and 35B-A3B Qwen models with supervised fine-tuning, reinforcement learning, and on-policy distillation. Averaged across six agentic benchmarks, these models outperform their corresponding base checkpoints by 8.7, 6.4, and 4.1 points, respectively. Ours-27B ranks second overall among the evaluated models and achieves the highest average scores on PawBench and ClawEval, outperforming models with over 100B total parameters on both benchmarks.
