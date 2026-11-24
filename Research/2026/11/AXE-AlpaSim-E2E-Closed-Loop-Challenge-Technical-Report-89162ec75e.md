---
title: "AXE: AlpaSim E2E Closed Loop Challenge Technical Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30511"
tags: ["AXE", "端到端自动驾驶", "闭环仿真"]
---

# AXE: AlpaSim E2E Closed Loop Challenge Technical Report

AlpaSim闭环挑战技术报告，结合模仿学习与仿真RL的选择式端到端规划。

[阅读原文](https://arxiv.org/abs/2611.30511)

## 内容

arXiv:2611.30511v1 Announce Type: cross
Abstract: This report presents a comprehensive pipeline for developing an end-to-end (E2E) autonomous driving model for the Physical AI AV Track. The framework consists of data curation, HD map auto-labelling, data-driven imitation learning, and simulator-based reinforcement learning. To ensure safety in the closed-loop setting, we introduce a selection-based E2E planning approach that leverages object detection and BEV segmentation to filter out trajectory candidates likely to cause collisions or off-road driving. Trained on NVIDIA NuRec and the NVIDIA PAI-AV dataset, our method scores a fixed vocabulary of trajectory candidates for collision, drivable-area compliance, and progress learned from simulated rollouts, and selects the best candidate that passes the filter. This design highlights the effectiveness of combining E2E planning with perception-based trajectory filtering for safe and reliable closed-loop autonomous driving.
