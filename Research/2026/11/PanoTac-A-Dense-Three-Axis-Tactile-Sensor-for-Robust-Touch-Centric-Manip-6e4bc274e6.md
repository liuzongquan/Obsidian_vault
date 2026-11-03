---
title: "PanoTac: A Dense Three-Axis Tactile Sensor for Robust Touch-Centric Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03520"
tags: ["PanoTac", "触觉传感器", "机器人操作"]
---

# PanoTac: A Dense Three-Axis Tactile Sensor for Robust Touch-Centric Manipulation

发布低成本三轴密集触觉指端PanoTac，12×32×3表征、60Hz、单价低于50美元，视触融合策略比纯视觉基线高46.7个百分点。

[阅读原文](https://arxiv.org/abs/2611.03520)

## 内容

arXiv:2611.03520v1 Announce Type: cross
Abstract: Contact-rich manipulation benefits from tactile feedback that captures both detailed contact geometry and interaction forces. When scooping grains, contact patterns help infer spoon orientation, while resistance transmitted through the grasp guides motion. To provide these complementary sensing capabilities, we present PanoTac, a low-cost, compliant tactile fingertip designed for dense three-axis tactile sensing. Each fingertip provides a $12 \times 32 \times 3$ tactile representation, with one normal ($z$) and two shear ($x$, $y$) response components at each taxel. The sensor operates at 60 Hz and costs less than $50 per fingertip. Sensor characterization quantifies response repeatability and consistency across sensor instances and contact locations. We integrate PanoTac into a robotic system with a visuo-tactile pipeline. Across test-tube preparation, grain scooping, and salt pouring, the resulting policies outperform vision-only baselines by an average of 46.7 percentage points. Ablations show that removing either spatial contact information or shear feedback reduces overall performance across the task suite. Our project page is available at https://panotac.github.io.
