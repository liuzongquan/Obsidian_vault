---
title: "DexCast: Learning Real-World Dexterous Control from Human Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14691"
tags: ["DexCast", "灵巧手控制", "人手视频"]
---

# DexCast: Learning Real-World Dexterous Control from Human Videos

提出DexCast框架，直接从单目RGB-D视频的手-物交互重建学习灵巧机器人手控制，无需遥操作，并用DexHand运动感知模块以紧凑潜表示条件化扩散策略，真实任务表现优异。

[阅读原文](https://arxiv.org/abs/2610.14691)

## 内容

arXiv:2610.14691v2 Announce Type: cross
Abstract: Recent advances in 3D hand-object interaction (HOI) perception have opened new opportunities for learning dexterous robotic skills from human videos. However, existing dexterous imitation learning methods often rely on costly and manually teleoperated robot demonstrations, requiring substantial human effort. Therefore, we build DEXCAST, a framework that learns dexterous robotic hand control directly from monocular RGB-D videos by leveraging joint HOI reconstructions, without requiring any teleoperation. Furthermore, how to model high-dimensional robotic hand motion and extract temporal context to inform future action generation remains a key challenge. To this end, we propose a DexHand Motion Perception Module (DMPM) to capture inter-joint coordination and temporal dependencies in compact latent representations that condition our diffusion policy. Extensive real-world experiments demonstrate that DEXCAST achieves exceptional performance across diverse dexterous manipulation tasks.
