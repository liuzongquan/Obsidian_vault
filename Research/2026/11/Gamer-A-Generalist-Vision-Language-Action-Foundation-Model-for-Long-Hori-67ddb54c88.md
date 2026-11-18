---
title: "Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18397"
tags: ["Gamer", "VLA基础模型", "游戏智能体"]
---

# Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent

提出Gamer通用视觉-语言-动作基础模型，结合多轮RL与云边推理，3D开放世界表现接近熟练玩家。

[阅读原文](https://arxiv.org/abs/2611.18397)

## 内容

arXiv:2611.18397v2 Announce Type: replace-cross
Abstract: We introduce Gamer, a generalist agent framework built for long-horizon tasks in complex interactive environments. Its end-to-end architecture combines perception, memory management, and multi-step reasoning. A shared training and deployment pipeline supports interaction with both conventional 2D graphical interfaces and complex 3D simulated worlds. We first continue pre-training on a dataset constructed from tens of thousands of hours of device-level keyboard and mouse interaction. These trajectories span simulated games and embodied environments, allowing the model to learn environmental dynamics across both physical and virtual domains. Sparse-thinking instruction tuning then substantially reduces redundant computation while preserving the reasoning needed for complex decisions. We train the policy for long-horizon interaction with a stable multi-turn reinforcement learning method that addresses finite context windows, accumulated rollout errors, and sparse rewards. For real-time interaction, a cloud-edge inference engine serves numerous simulated game environments concurrently, supports unbounded-context execution, and keeps online inference latency low. Across multiple challenging 3D open-world games, Gamer demonstrates solid generalization and operational efficiency comparable to skilled players. It also achieves competitive results on a range of conventional 2D game benchmarks. These results suggest that even repetitive keyboard and mouse trajectories can support substantial gains from scaling data and learning algorithms. Training on these trajectories helps Gamer learn complex skills more steadily in environments with both physical and digital properties. This approach offers a path toward generalist agents that can interact across digital and physical worlds.
