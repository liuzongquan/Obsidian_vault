---
title: "MADS: Multi-Agent Dialog Simulation for Robust Conversational Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12757"
tags: ["MADS", "对话模拟", "鲁棒性"]
---

# MADS: Multi-Agent Dialog Simulation for Robust Conversational Agents

提出MADS多智能体对话模拟数据生成管道，注入对抗对话，构建含1095段对话的MADS-Bench并训练鲁棒智能体。

[阅读原文](https://arxiv.org/abs/2610.12757)

## 内容

arXiv:2610.12757v1 Announce Type: new
Abstract: Task-oriented conversational agents remain fragile under realistic conditions, especially when users exhibit non-cooperative behavior. Existing function-calling benchmarks underrepresent adversarial conversation trajectories, thereby limiting the training resources available for developing robust agents. We present MADS (Multi-Agent Dialog Simulation), a synthetic data generation pipeline that produces structured, diverse dialogue trajectories. We inject adversarial conversation, producing validated conversation trajectories that capture realistic, unhappy paths. Using MADS, we construct MADS-Bench: a benchmark spanning six domains, 55 personas, and 1095 conversations, with approximately 66% of conversations containing failure-prone conversation scenarios. We evaluate the robustness of the trained models using a two-stage training approach that combines supervised fine-tuning (SFT) and reinforcement learning with verifiable rewards (RLVR).
