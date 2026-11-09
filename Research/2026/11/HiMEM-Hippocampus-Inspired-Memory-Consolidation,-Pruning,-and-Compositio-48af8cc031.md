---
title: "HiMEM: Hippocampus-Inspired Memory Consolidation, Pruning, and Composition for Vision-Language-Action Models in 3D Scenes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09355"
tags: ["HiMEM", "VLA记忆", "LIBERO"]
---

# HiMEM: Hippocampus-Inspired Memory Consolidation, Pruning, and Composition for Vision-Language-Action Models in 3D Scenes

提出海马体启发的VLA记忆巩固、剪枝与组合机制，pi_0在LIBERO成功率升至98.2%。

[阅读原文](https://arxiv.org/abs/2611.09355)

## 内容

arXiv:2611.09355v1 Announce Type: cross
Abstract: Memory plays a crucial role in long-horizon task execution and cross-task generalization for Vision-Language-Action (VLA) models operating in complex 3D scenes. However, existing VLA memory mechanisms suffer from memory noise, particularly in complex 3D scenes, as stored episodic memories contain extensive redundant details about scene layouts, object configurations, and robot-specific states, which obscure generalizable manipulation principles and hinder cross-task transfer. To address this challenge, we first introduce a hippocampus-inspired memory consolidation mechanism that synthesizes extensive episodic experiences into a compact set of essential semantic memories, enabling VLA models to derive generalizable principles from practical experience. Second, we propose an episodic memory pruning mechanism that removes redundant episodic memories whose contents are captured by consolidated semantic memories, thereby increasing effective memory capacity and improving long-horizon task execution. Finally, to handle complex task scenarios, we develop a flexible memory composition mechanism that jointly leverages multiple episodic and semantic memories to enhance cross-scenario generalization. Experiments on LIBERO, LIBERO-Plus demonstrate the effectiveness of HiMEM across different VLA backbones, improving the average success rate of pi\_0 from 91.88% to 98.20% on LIBERO.
