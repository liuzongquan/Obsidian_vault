---
title: "PhysicsSliders: Learning Physical Controls for Audio Foley Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18597"
tags: ["PhysicsSliders", "音频拟音", "物理控制"]
---

# PhysicsSliders: Learning Physical Controls for Audio Foley Generation

提出PhysicsSliders，在15个材质、几何与接触参数上训练生成模型以响应物理控制，在18类撞击声中平均分组Spearman相关达0.976。

[阅读原文](https://arxiv.org/abs/2610.18597)

## 内容

arXiv:2610.18597v1 Announce Type: cross
Abstract: Physical properties provide intuitive controls for sounds made by interacting objects. The challenge is to make a generative model respond predictably to these controls, both individually and in combination. We present \method\ (PXS), trained on simulated contact sounds with 15 material, geometry and contact parameters. Two separately trained variants accept direct parameter inputs or numerical captions. PXS controls hardness, size, speed and damping, supports room descriptions and produces spectrally distinct outputs at fixed targets. When controlling damping and size together, specifying thickness improves frequency accuracy and joint target delivery. Measurements from real recordings define effective-damping targets, which simulator inversion maps to generation inputs without real-audio fine-tuning. Across 18 impact classes from five real-audio datasets, PXS-Physical follows these targets with mean grouped Spearman correlation $\rho=0.976$ and class-median error 0.094 dex (a factor of 1.24).
