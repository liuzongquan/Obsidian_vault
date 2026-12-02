---
title: "CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01376"
tags: ["CounterStrike-25K", "多视角数据", "多智能体模仿"]
---

# CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

发布约2.5万玩家小时CS2多视角数据集，含约7000场比赛、同步十视角与状态标注，支持多智能体模仿学习。

[阅读原文](https://arxiv.org/abs/2612.01376)

## 内容

arXiv:2612.01376v1 Announce Type: new
Abstract: Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-Strike 2 gameplay across ~7,000 matches and ~130,000 rounds. The dataset includes ~1,250 hours of synchronized gameplay with all ten first-person views available simultaneously (~3,250 hours with at least two views), paired with audio, replay-derived controls, game state and events, plus player and weapon segmentation masks, camera parameters and bounding boxes, as well as ground-truth depth and 3D poses for selected subsets. We release the dataset and its rendering pipeline to support multi-agent imitation learning and shared-world modeling.
