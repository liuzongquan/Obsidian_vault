---
title: "An offline approach to fNIRS-guided reinforcement learning for robot behavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14393"
tags: ["fNIRS", "脑信号", "机器人RL"]
---

# An offline approach to fNIRS-guided reinforcement learning for robot behavior

探索用fNIRS脑信号调制机器人RL，在离线数据下提升轨迹优先级与Q目标学习。

[阅读原文](https://arxiv.org/abs/2607.14393)

## 内容

arXiv:2607.14393v3 Announce Type: replace-cross
Abstract: Human-in-the-loop Reinforcement Learning has become a popular approach for training, finetuning, and aligning robot behavior with user preferences. Our paper explores the feasibility of using brain signals via functional near-infrared spectroscopy (fNIRS) to modulate robot learning in simulation. We compare agents trained on passive (observational) versus active (demonstrative) interaction tasks, and test multiple methods for enhancing the RL algorithm with the neural signal, focusing on parameter augmentation in contrast to replacement. We further examine how model granularity and noise affect agent learning. Our results show that this framework is effective. The neural signal improves learning when augmenting trajectory priorities and state-action q-targets. Additionally, the framework learns successfully from offline data, offering a practical alternative for settings where real-time BCI setups are impractical or only limited data is available.
