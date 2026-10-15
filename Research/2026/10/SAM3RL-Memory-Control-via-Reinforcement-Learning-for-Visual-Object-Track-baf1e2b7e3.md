---
title: "SAM3RL: Memory Control via Reinforcement Learning for Visual Object Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19931"
tags: ["SAM3RL", "强化学习", "目标跟踪"]
---

# SAM3RL: Memory Control via Reinforcement Learning for Visual Object Tracking

用强化学习训练轻量记忆控制器决定哪些帧进入SAM 3记忆库，在12项跟踪与视频分割基准中的10项取得SOTA。

[阅读原文](https://arxiv.org/abs/2610.19931)

## 内容

arXiv:2610.19931v1 Announce Type: new
Abstract: Segment Anything Model 3 (SAM 3) is a foundation model for image and video segmentation that sets the state of the art in visual object tracking. Its tracker, inherited from SAM 2, stores information from past frames in a memory bank, managed by a simple First-In-First-Out rule, allowing temporal consistency in complex videos. Several recent methods improve SAM 2 with hand-crafted memory update rules, each targeting a specific failure mode, such as distractors, occlusions, or object motion. However, their gains transfer only partially to the stronger SAM 3 backbone. We instead present a more general, data-driven approach that frames memory control as a sequential decision-making task. SAM3RL is an extension of the SAM 3 tracker with a lightweight memory controller, trained by reinforcement learning, that decides which frames enter the memory bank in order to maximize tracking performance. SAM3RL sets a new state of the art on 10 of 12 tracking and video object segmentation benchmarks, outperforming all hand-crafted rules without any runtime overhead. The same approach applied to SAM 2 gives SAM2RL, which outperforms hand-crafted rules on 9 of the 12 benchmarks, showing the generality of our method across model generations.
