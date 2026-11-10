---
title: "From Game Generation to Game Playing: Fully Automated Ability Training for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11136"
tags: ["Script2Play", "VLA", "游戏生成"]
---

# From Game Generation to Game Playing: Fully Automated Ability Training for Vision-Language-Action Models

提出自动生成游戏环境与专家演示的框架，用150.3小时合成数据后训练4B VLA模型Script2Play。

[阅读原文](https://arxiv.org/abs/2611.11136)

## 内容

arXiv:2611.11136v1 Announce Type: new
Abstract: Training vision-language-action (VLA) models to follow gameplay instructions across diverse games is limited by the cost of collecting demonstrations. We introduce a framework that automatically generates game environments and expert demonstrations. An LLM-powered agent uses game-building tools to construct executable environments and tasks targeting specified skills. Programmatic experts then use privileged simulator state to generate aligned instructions, rendered observations, and keyboard and mouse actions. We train our game policy, Script2Play, by post-training a 4B vision-language model with behavior cloning on 150.3 hours of synthetic Minecraft and Roblox gameplay, without human gameplay demonstrations or reinforcement learning. Evaluation on multiple public game benchmarks demonstrates that Script2Play follows gameplay instructions effectively and generalizes across game engines, highlighting the effectiveness of targeted synthetic supervision.
