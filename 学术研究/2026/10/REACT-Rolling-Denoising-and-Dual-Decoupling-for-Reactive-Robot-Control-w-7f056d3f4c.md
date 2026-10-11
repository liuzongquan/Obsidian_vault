---
title: "REACT: Rolling Denoising and Dual Decoupling for Reactive Robot Control with VLA Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12007"
tags: ["REACT", "VLA控制", "滚动去噪"]
---

# REACT: Rolling Denoising and Dual Decoupling for Reactive Robot Control with VLA Models

提出REACT滚动去噪框架，使流式VLA更反应灵敏，在RoboTwin与真机任务提升成功率并降低延迟。

[阅读原文](https://arxiv.org/abs/2610.12007)

## 内容

arXiv:2610.12007v1 Announce Type: cross
Abstract: Flow-based vision-language-action (VLA) models generate action chunks for temporally coherent robot motion, but chunked control creates a fundamental closed-loop trade-off: long chunks provide smooth execution, whereas frequent replanning improves reactivity at the cost of action discontinuities. We introduce REACT, a rolling-denoising framework that makes flow-based VLAs more reactive while preserving long-horizon context. Instead of regenerating entire action chunks from scratch, REACT maintains a persistent action buffer with staggered flow timesteps. At each control step, the full horizon is denoised using the latest observation, the cleanest action block is executed, partially refined future blocks are shifted forward, and fresh noise is appended to the tail. As a result, each executed action block is refined across multiple recent observations before deployment. To support real-time control, we further introduce dual decoupling, which separates sensing, VLM encoding, DiT denoising, and action execution, enabling high-frequency observation updates and action streaming under practical compute constraints. Across the RoboTwin 2.0 simulation benchmark and real-world tasks spanning bimanual manipulation and dynamic control on multiple robot platforms, REACT improves task success and reduces reaction latency while producing smoother trajectories than frequent-replanning and asynchronous baselines.
