---
title: "ReView: Online Zero-Shot 3D Instance Segmentation by Revisiting Past Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38008"
tags: ["ReView", "3D实例分割", "零样本"]
---

# ReView: Online Zero-Shot 3D Instance Segmentation by Revisiting Past Views

提出ReView免训练在线零样本3D实例分割，用过去视角掩码投票修正并给出观测一致性置信度，ScanNet200上AP最高。

[阅读原文](https://arxiv.org/abs/2611.38008)

## 内容

arXiv:2611.38008v1 Announce Type: new
Abstract: Online zero-shot 3D instance segmentation identifies objects during scanning without training on 3D instance annotations. Existing methods incrementally associate 2D masks to build 3D instances. However, segmentation errors and missed instances can persist as observations accumulate. Moreover, some methods assign identical confidence scores to all instances, leaving reliable and unreliable instances indistinguishable. We observe that masks from different past viewpoints can reveal errors in accumulated instances, while their agreement with an instance indicates its reliability. We therefore propose ReView, a training-free framework that revisits accumulated instances at query time using only observations collected so far, without changing the online association process. For each instance, ReView finds the best-matching 2D mask in each valid past view. In view-consensus refinement, these masks provide votes on visible points from views with sufficient agreement, removing wrongly included points and adding missing ones before connectivity cleanup. Reusing the same matches, ReView averages agreement across all valid views to obtain an observation-consistency confidence for ranking instances. To recover missed objects, track-based recovery adds candidates from temporal mask tracks after overlap checks and duplicate suppression. Experiments on ScanNet200 and SceneNN show that ReView achieves the highest AP among the compared online and offline methods. Code is available at https://github.com/zhangyuanyang21/ReView-3DIS.
