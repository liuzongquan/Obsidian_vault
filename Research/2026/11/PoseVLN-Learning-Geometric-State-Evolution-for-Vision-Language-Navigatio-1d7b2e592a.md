---
title: "PoseVLN: Learning Geometric State Evolution for Vision-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32218"
tags: ["PoseVLN", "视觉语言导航", "位姿"]
---

# PoseVLN: Learning Geometric State Evolution for Vision-Language Navigation

PoseVLN联合学习导航决策与几何状态演化，R2R-CE/RxR-CE成功率提升2.6/2.9个百分点。

[阅读原文](https://arxiv.org/abs/2611.32218)

## 内容

arXiv:2611.32218v1 Announce Type: new
Abstract: Vision-Language Navigation (VLN) requires an embodied agent to relate past experience, current spatial state, and future motion while following natural-language instructions. Recent approaches improve these capabilities through long-horizon memory, state-aware reasoning, and future prediction, yet these components are often modeled separately, leaving navigation state evolution insufficiently connected across time. We argue that camera pose provides a natural geometric representation for bridging past, present, and future states. Based on this insight, we propose PoseVLN, a pose-aware VLN framework that jointly learns navigation decisions and geometric state evolution. PoseVLN organizes visual memory and the current observation in an episode-relative coordinate frame, and jointly predicts the next K navigation actions together with a local $\Delta$Pose over the same horizon. The predicted $\Delta$Pose is composed with the current trajectory-level pose to obtain the future pose state, which is recursively propagated throughout navigation, forming a continuous geometric state evolution from past memory to future motion. Experiments on the R2R-CE and RxR-CE Val-Unseen splits demonstrate the effectiveness of explicitly modeling geometric state evolution, with PoseVLN outperforming the strongest compared baselines by 2.6 and 2.9 percentage points in success rate, respectively, using only single RGB observations.
