---
title: "DriveEL: Learning to Drive from Experience"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01252"
tags: ["DriveEL", "经验学习", "自动驾驶"]
---

# DriveEL: Learning to Drive from Experience

提出首个自动驾驶经验学习框架DriveEL，用LLM从在策略轨迹提取驾驶经验，并以两阶段训练内化，在多个仿真基准提升规划性能。

[阅读原文](https://arxiv.org/abs/2612.01252)

## 内容

arXiv:2612.01252v1 Announce Type: new
Abstract: Autonomous driving is commonly optimized with human-provided supervision, from expert demonstrations in behavior cloning to manually designed rewards in reinforcement learning. Experience learning offers a new paradigm in which agents extract reusable knowledge from their own behaviors and outcomes to improve their policies. Motivated by this paradigm, we introduce DriveEL, the first experience learning framework for autonomous driving. DriveEL extracts reusable driving principles from on-policy trajectories through an LLM-based experience extraction pipeline that analyzes driving scenes, behaviors, and evaluation feedback. To effectively leverage these experiences, we propose a two-stage training strategy that establishes experience utilization and progressively internalizes its advantages. In Stage 1, we use experience-guided SFT to establish the policy's ability to leverage extracted experiences for improved planning. In Stage 2, experience internalization employs on-policy context distillation to transfer the experience-guided advantage to the experience-free policy through distributional supervision on student-generated trajectories. We iteratively alternate experience-guided SFT and experience internalization within Stage 2 to establish and internalize new experience advantages. This iterative process enables progressive policy improvement through repeated experience utilization and internalization. Extensive experiments on Senna-2, NAVSIM v2, and HUGSIM demonstrate superior planning performance across diverse evaluation settings.
