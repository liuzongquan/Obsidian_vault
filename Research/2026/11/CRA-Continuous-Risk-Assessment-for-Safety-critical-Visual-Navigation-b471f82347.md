---
title: "CRA: Continuous Risk Assessment for Safety-critical Visual Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22080"
tags: ["CRA", "风险评估", "视觉导航"]
---

# CRA: Continuous Risk Assessment for Safety-critical Visual Navigation

论文提出CRA连续风险评估框架，用RGB与LiDAR估计动能、势能、接触严重度与热风险，并在模拟餐厅场景验证。

[阅读原文](https://arxiv.org/abs/2611.22080)

## 内容

arXiv:2611.22080v1 Announce Type: cross
Abstract: Traditional safety-critical control methods often rely on predefined constraints that separate states into safe and unsafe regions. While recent studies have extended geometric safety toward semantic safety, real-world safety is rarely purely binary. The risk associated with an object or human can vary continuously with its physical properties, like motion, and interaction context; for example, a person carrying a heavy object or a hot object moving at high speed may require a different safety response from an ordinary static obstacle. In this paper, we propose a vision-based continuous risk assessment framework for safety-critical visual navigation. Our method uses RGB and LiDAR observations to estimate four risk factors (kinetic, potential, contact-severity, and thermal) and combines them into a continuous risk score for each assessed object or person. These estimates are integrated into a Poisson safety function with a Laplace guidance field as a safety filter, enabling online monitoring and intervention in open-world robot navigation. We demonstrate the proposed method in a simulated restaurant scene.
