---
title: "World Turing Machine: Learning Read-Write Memory for 3D Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00140"
tags: ["世界图灵机", "读写记忆", "3D世界模型"]
---

# World Turing Machine: Learning Read-Write Memory for 3D Worlds

提出世界图灵机WTM，在地址-内容记忆上学习读写完成3D世界建模，ViewSuite任务成功率68.5%。

[阅读原文](https://arxiv.org/abs/2612.00140)

## 内容

arXiv:2612.00140v1 Announce Type: new
Abstract: Spatial world modeling requires collecting evidence across viewpoints and maintaining it in a persistent state for predictions at unobserved views. However, organizing and accessing such accumulated information over time remains a central challenge. In this study, we introduce the World Turing Machine (WTM), which addresses this through learned read-write computation over an Address-Content memory. This memory evolves with observations, while the learned read-write operations remain fixed at inference. Before each write, the Reader predicts incoming visual features from the current memory and the condition. The Writer reuses the Reader's access weights to correct Content with prediction residuals and update Address with observation-derived geometric evidence. Local and global predictive objectives train acquisition, retention, and inference across viewpoints without directly supervising memory. The same Reader supports forward prediction at unvisited poses and inverse pose matching against target-frame features, without an additional localization head. On ScanNet, WTM outperforms evaluated novel-view synthesis and feed-forward 3D reconstruction baselines in held-out feature prediction. With a simple search over candidate poses, WTM achieves 68.5% success on ViewSuite tasks without task-specific policy training, surpassing ViewAgent by 15.9 percentage points, with lower computation and latency. Analyses reveal emergent spatial organization during online memory formation and show that the learned read-write mechanism generalizes across 3D environments. Project page: https://mingrui-wu.github.io/worldtm/
