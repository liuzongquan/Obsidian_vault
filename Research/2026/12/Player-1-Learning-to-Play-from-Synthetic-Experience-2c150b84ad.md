---
title: "Player-1: Learning to Play from Synthetic Experience"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.20584"
tags: ["Player-1", "游戏Agent", "合成经验RL"]
---

# Player-1: Learning to Play from Synthetic Experience

提出Player-1后训练框架与16个合成环境Gym，9B模型在MineDojo-300成功率38.33%，超过最强基线23.29%。

[阅读原文](https://arxiv.org/abs/2610.20584)

## 内容

arXiv:2610.20584v2 Announce Type: replace-cross
Abstract: Computer-use agents have demonstrated strong capabilities in interpreting screens and executing keyboard and mouse actions. However, games, with their visually rich worlds and diverse mechanics, remain challenging and offer a demanding next step toward general digital control. Current game-agent learning pipelines often rely on large-scale demonstrations with limited coverage of dynamic game states, while scalable environments for interactive training remain difficult to obtain. We introduce Player-1, a post-training framework for learning to play from synthetic experience. We extend the computer-use action space with relative pointer motion, sustained inputs, and composite actions. For supervised initialization, we construct Player-1-Data, 6,044 curated gameplay trajectories with annotated task instructions and per-step reasoning. To support interactive reinforcement learning, we develop Player-1-Gym, sixteen synthetic 2D and 3D environments designed around recurring control demands shared across games. Programmatically verifiable rewards and randomized observations and control dynamics support multi-environment reinforcement learning with PPO. The resulting Player-1-9B and Player-1-35B-A3B improve MineDojo-300 success over their SFT policies by 27.8 and 17.7 percentage points, respectively. Player-1-9B reaches 38.33% success compared with 23.29% for the strongest evaluated baseline, with further gains over SFT on ViZDoom-10 and GameWorld. Further analyses show increasing use of composite actions during RL and confirm that cross-game transfer scales with synthetic environment diversity. We demonstrate that learning from synthetic experience substantially improves gameplay performance beyond supervised initialization and enables transfer beyond the RL training suite, while broadly preserving base-model general capabilities.
