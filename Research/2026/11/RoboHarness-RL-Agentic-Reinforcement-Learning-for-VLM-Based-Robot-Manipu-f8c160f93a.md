---
title: "RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32016"
tags: ["RoboHarness", "VLM机器人", "多轮RL"]
---

# RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation

提出RoboHarness-RL用多轮强化学习提升VLM机器人工具调用，在RoboTwin和LIBERO提升成功率。

[阅读原文](https://arxiv.org/abs/2611.32016)

## 内容

arXiv:2611.32016v1 Announce Type: cross
Abstract: Agentic harnesses enable frontier vision-language models (VLMs) to manipulate robots through perception, planning, and control tools, yet achieving comparable performance with compact open-weight VLMs remains challenging. We present RoboHarness-RL, an agentic reinforcement learning framework for improving VLM-based robot manipulation through tool calls. Starting from supervised fine-tuning on successful teacher demonstrations, the VLM further improves through multi-turn reinforcement learning with task-outcome rewards, without relying on vision-language-action models or world action models. To support efficient multi-turn training, we develop LiteHarness, which uses hierarchical memory to keep interaction contexts compact while preserving task performance. With Qwen3.5-9B, RL raises success from 31.2% to 44.0% on RoboTwin 2.0 and from 57.8% to 73.3% on LIBERO-Pro; these gains extend to randomized RoboTwin scenes unseen during training (26.4% to 38.0%). Behavioral analysis further shows that RL reduces repetitive-call rates by up to $4\times$, shortens successful executions, and improves recovery from negative feedback. Project page: https://aim-uofa.github.io/RoboHarness-RL/
