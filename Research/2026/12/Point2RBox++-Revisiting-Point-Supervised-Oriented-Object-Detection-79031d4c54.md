---
title: "Point2RBox++: Revisiting Point-Supervised Oriented Object Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02039"
tags: ["Point2RBox++", "点监督", "旋转目标检测"]
---

# Point2RBox++: Revisiting Point-Supervised Oriented Object Detection

系统重构点监督旋转目标检测，提出Point2RBox-v2/v3/++逐步缩小与全监督方法差距。

[阅读原文](https://arxiv.org/abs/2612.02039)

## 内容

arXiv:2612.02039v1 Announce Type: cross
Abstract: Driven by the growing need for oriented object detection (OOD), learning from point annotations under a weakly-supervised framework has emerged as a promising alternative to costly and laborious manual labeling. However, due to the absence of angle and scale information inherent to point supervision, existing methods still underperform relative to fully supervised detectors by a substantial margin, which impedes their deployment in real-world applications. Through a thorough and systematic rethinking of point supervision, this paper addresses these challenges from multiple complementary perspectives. From a network architecture perspective, it resolves the label assignment issue arising from the incompatibility between point supervision and FPN layers. From a self-supervision standpoint, it learns angle and scale information without explicit supervisory signals. From a pseudo-labeling viewpoint, it establishes a comprehensive pipeline spanning construction, selection, and utilization, thereby formulating robust supervision tasks. Building upon these components, we present a series of point-supervised oriented object detection frameworks, namely Point2RBox-v2, Point2RBox-v3, and Point2RBox++, each of which progressively enhances the previous one. Collectively, these frameworks are both effective and robust, significantly narrowing the performance gap with fully supervised methods across diverse benchmark datasets.
