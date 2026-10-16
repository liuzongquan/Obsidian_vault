---
title: "Value-Guided Repulsion for Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20190"
tags: ["VRQL", "离线强化学习", "价值引导排斥"]
---

# Value-Guided Repulsion for Offline Reinforcement Learning

提出VRQL，将Q值融入粒子交互场，在OGBench和D4RL上取得竞争力。

[阅读原文](https://arxiv.org/abs/2610.20190)

## 内容

arXiv:2610.20190v1 Announce Type: new
Abstract: Drifting models have emerged as a highly efficient and stable paradigm for policy design in offline reinforcement learning (RL). However, standard drift policies determine repulsion solely from geometric relationships among generated actions and therefore cannot distinguish them by expected value. To address this limitation, we introduce Value-Guided Repulsion Q-Learning (VRQL) to integrate action value estimates into the particle interaction field. For each state, VRQL combines geometric kernel distance with a normalized Q value scaling. This mechanism assigns greater repulsive influence to particles with lower values while strictly retaining attraction toward behavior action. Consequently, this value-guided interaction field aligns behavior regularization with policy improvement without adding an auxiliary behavior model stage. On 50 OGBench task configurations and 6 D4RL AntMaze configurations, VRQL demonstrates highly competitive performance against established baselines, suggesting that value-guided particle interaction is an effective method for offline RL.
