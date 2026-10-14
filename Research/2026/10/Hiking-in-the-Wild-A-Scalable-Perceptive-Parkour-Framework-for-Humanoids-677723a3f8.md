---
title: "Hiking in the Wild: A Scalable Perceptive Parkour Framework for Humanoids"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.07718"
tags: ["人形机器人", "感知跑酷", "地形边缘检测"]
---

# Hiking in the Wild: A Scalable Perceptive Parkour Framework for Humanoids

提出端到端感知式人形机器人跑酷框架，Unitree G1上实现最高2.5米每秒复杂地形行走。

[阅读原文](https://arxiv.org/abs/2601.07718)

## 内容

arXiv:2601.07718v2 Announce Type: replace-cross
Abstract: Achieving robust humanoid locomotion in complex, unstructured environments requires transitioning from reactive proprioception to proactive perception. However, integrating exteroception remains a significant challenge: existing approaches often fail to achieve high-speed, stable locomotion across diverse, unstructured terrains. In this work, we present Hiking in the Wild, an extensible, end-to-end perceptive legged parkour framework designed for robust humanoid hiking. Our approach maps depth inputs and proprioception directly to joint actions, without relying on external localization and mapping. To ensure safety and training stability, we introduce two key mechanisms: a foothold safety mechanism combining extensible Terrain Edge Detection with Foot Volume Points to reduce catastrophic slippage on edges, and a Flat Patch Sampling strategy that mitigates reward hacking by generating feasible navigation targets. Extensive experiments on the Unitree G1 humanoid robot demonstrate that our policy enables robust traversal of complex terrains at speeds up to 2.5 m/s.
