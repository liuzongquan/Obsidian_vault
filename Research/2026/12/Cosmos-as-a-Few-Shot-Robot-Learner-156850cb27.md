---
title: "Cosmos as a Few-Shot Robot Learner"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05803"
tags: ["Cosmos3-Nano", "少样本机器人学习", "世界模型读出头"]
---

# Cosmos as a Few-Shot Robot Learner

研究冻结Cosmos3-Nano-16B仅训练轻量行为克隆头做少样本机器人学习，发现中层理解特征与去噪早期生成特征更优，5次示范下与R3M相当。

[阅读原文](https://arxiv.org/abs/2612.05803)

## 内容

arXiv:2612.05803v1 Announce Type: cross
Abstract: Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task. Control performance depends strongly on readout location, denoising stage, and robot-state conditioning. Understanding features from middle layers outperform final-layer features on MetaWorld and Kitchen; generation features extracted early in denoising outperform later readouts across all benchmarks in the stateless setting. State conditioning further improves MetaWorld performance, with benefits varying across benchmarks. Selected readouts are competitive with R3M at five demonstrations but lag at larger budgets. These findings motivate a broader goal for world models: learning generalizable world representations that serve as a reusable foundation for rapid adaptation across tasks and environments.
