---
title: "RICOLA: Rigid Component Discovery without Labels from 3D Trajectories"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37520"
tags: ["RICOLA", "刚性组件发现", "3D轨迹"]
---

# RICOLA: Rigid Component Discovery without Labels from 3D Trajectories

提出RICOLA自监督框架，从3D轨迹中发现无标签刚性组件，融合运动与外观特征。

[阅读原文](https://arxiv.org/abs/2611.37520)

## 内容

arXiv:2611.37520v1 Announce Type: new
Abstract: Understanding dynamic scenes goes beyond observing how objects move to reasoning about how they are physically organized. Rigid components offer a compact representation of scene structure through 3D rotations and translations, while 3D point trajectories provide motion cues for discovering them. However, noisy trajectories make motion relationships ambiguous, and rigidity consistency alone cannot prevent unnecessary fragmentation. We propose a self-supervised framework that jointly learns trajectory representations and rigid-component assignments by fusing motion and appearance features with competitive slot attention. A novel motion-aware redundancy regularizer complements geometric rigidity constraints to encourage compact decompositions while preserving distinct rigid motions. Without ground-truth component annotations or rigid poses, our method discovers temporally consistent rigid components across rigid and articulated scenes. Experiments on Kubric and iTACO outperform current unsupervised methods and achieve competitive performance to supervised methods across different trajectory sources.
