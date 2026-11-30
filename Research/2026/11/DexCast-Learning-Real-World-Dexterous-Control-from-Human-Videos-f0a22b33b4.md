---
title: "DexCast: Learning Real-World Dexterous Control from Human Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.14691"
tags: ["DexCast", "灵巧手", "人类视频学习"]
---

# DexCast: Learning Real-World Dexterous Control from Human Videos

提出DexCast，直接从单目RGB-D人类视频学习灵巧手控制，无需遥操作，并用运动感知模块为扩散策略提供时序条件。

[阅读原文](https://arxiv.org/abs/2610.14691)

## 内容

arXiv:2610.14691v3 Announce Type: replace-cross
Abstract: Recent advances in 3D hand-object interaction (HOI) perception have opened new opportunities for learning dexterous robotic skills from human videos. However, existing dexterous imitation learning methods often rely on costly and manually teleoperated robot demonstrations, requiring substantial human effort. Therefore, we build DEXCAST, a framework that learns dexterous robotic hand control directly from monocular RGB-D videos by leveraging joint HOI reconstructions, without requiring any teleoperation. Furthermore, how to model high-dimensional robotic hand motion and extract temporal context to inform future action generation remains a key challenge. To this end, we propose a DexHand Motion Perception Module (DMPM) to capture inter-joint coordination and temporal dependencies in compact latent representations that condition our diffusion policy. Extensive real-world experiments demonstrate that DEXCAST achieves exceptional performance across diverse dexterous manipulation tasks.
