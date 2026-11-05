---
title: "Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02474"
tags: ["Gnomon4D", "世界动作模型", "机器人"]
---

# Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling

提出Gnomon4D联合生成未来视频、机器人动作与4D几何运动场，在RoboTwin 2.0等基准领先。

[阅读原文](https://arxiv.org/abs/2611.02474)

## 内容

arXiv:2611.02474v2 Announce Type: replace
Abstract: World-action models (WAMs) predict scene changes to guide robot actions, yet their RGB futures entangle state changes with appearance and lack 3D geometry. Recent WAMs add geometry as a training signal or a control interface, or build native 3D models, but decide what geometry to model rather than how the action should read it. Intuitively, control-relevant cues lie at embodiment--object interactions and their transitions, yet probing existing WAMs reveals that their action attention underweights these interactions in favor of the rest of the embodiment. To focus the action on these interactions, we present Gnomon4D, a WAM that jointly generates future video, robot actions, and GeoDelta, a video-aligned 4D geometric motion field recording the image-plane displacement and depth change of embodiment and object points. With the embodiment and objects in one field, their relative motion, which marks an interaction, can be read off. Guided by this motion and the task, Interaction-Salient Attention (InSAttn) selects where the action reads, and Transition-Anchored Aggregation (TransAgg) selects when, around grasp and release. As GeoDelta encodes surface motion rather than embodiment-specific controls, it serves as a human--robot quasi-action that links action-free pretraining on EgoManip-5000H, which we curate, to robot mid-training on Robot-30H. Gnomon4D leads on RoboTwin~2.0, VLABench, and RoboDojo, and outperforms real-robot baselines, especially under visual shifts. Project page: https://droliven.github.io/Gnomon4D.
