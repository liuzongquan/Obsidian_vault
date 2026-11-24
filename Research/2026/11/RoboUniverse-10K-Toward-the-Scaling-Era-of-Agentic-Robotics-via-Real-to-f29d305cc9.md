---
title: "RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31002"
tags: ["RoboUniverse-10K", "Real2Sim", "具身智能"]
---

# RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments

发布含10,807个可重置物理环境的RoboUniverse-10K及零样本基准，前沿模型成功率85.8%而开源基线仅2.6-10.0%，并训练出35B-A3B模型。

[阅读原文](https://arxiv.org/abs/2611.31002)

## 内容

arXiv:2611.31002v1 Announce Type: cross
Abstract: Agentic Robotics, in which foundation models act as coding agents to control robots through executable programs, has emerged as a compelling paradigm for embodied intelligence. Yet unlike software engineering, where massive executable environments power post-training, robotics remains constrained by small, manual benchmarks and in-distribution evaluation. To bridge this gap, we introduce RoboUniverse-10K, 10,807 interactive, resettable, and verifiable physics environments built from real-world videos via an automated Real2Sim and quality assurance pipeline. Each runs in an isolated, Harbor-compatible harness that hides privileged states and grading logic to mirror real-world sensing. From the same pipeline, we hold out 500 unseen tasks to establish RoboUniverse-Verified, an expert-verified zero-shot benchmark. Evaluating 11 closed- and open-source models reveals a huge gap: frontier models reach 85.8\% success, while open-source baselines lag at 2.6\% to 10.0\%, bottlenecked by low-level grasping, deformable-object manipulation, and post-contact physical control. Finally, we collect about 17K multi-turn trajectories totaling 0.79B tokens with GPT-6 Astra and perform full-parameter supervised fine-tuning on Qwen3.6-35B-A3B, yielding RoboUniverse-35B-A3B. Our model achieves substantial zero-shot gains on RoboUniverse-Verified, lifting the success rate from 0.8\% to 21.2\%, while achieving zero-shot task completions across LIBERO-MAX, RoboCasa, RoboTwin 2.0, and a real Franka arm. We open-source the RL-ready environments and model to lay the foundation for large-scale reinforcement learning in Agentic Robotics.
