---
title: "DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01411"
tags: ["DexUnity", "世界模型", "灵巧操作"]
---

# DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation

提出DexUnity框架，结合人类第一视角视频与机器人演示，用共享几何表示预测手部动作条件下的未来视频，超越视频预测基线。

[阅读原文](https://arxiv.org/abs/2612.01411)

## 内容

arXiv:2612.01411v1 Announce Type: new
Abstract: Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning. In dexterous manipulation, accurate prediction requires capturing fine-grained finger coordination, since subtle changes in hand kinematics can alter hand-object contacts and subsequent object motion. Collecting diverse demonstrations with dexterous robotic hands at scale remains costly. Egocentric human videos offer abundant examples of finger coordination and hand-object interactions, while robot demonstrations ground predictions in the kinematics and visual appearance of the target robot. To this end, we propose DexUnity, a framework that combines these complementary data sources for action-conditioned video prediction. Within DexUnity, UniDexLab systematically evaluates action representations and conditioning strategies, and UniDexWorld uses a shared geometric representation of human and robotic hand actions to predict future egocentric video frames conditioned on hand actions and camera trajectories. UniDexWorld consistently outperforms video prediction baselines across human and robot datasets. Experiments with Human-to-Dex demonstrate cross-embodiment transfer by synthesizing videos of dexterous robotic manipulation conditioned on hand actions extracted from human demonstrations. Code and model weights will be soon released.
