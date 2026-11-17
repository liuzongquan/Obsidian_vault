---
title: "SynPanZ: A Synthetic Dataset to Improve Multi-Animal Pose Estimation in Chimpanzees (Pan troglodytes)"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18674"
tags: ["SynPanZ", "黑猩猩姿态", "合成数据集"]
---

# SynPanZ: A Synthetic Dataset to Improve Multi-Animal Pose Estimation in Chimpanzees (Pan troglodytes)

发布合成黑猩猩姿态数据集SynPanZ，加入约三倍合成帧使实例覆盖率从12.34%升至22.54%。

[阅读原文](https://arxiv.org/abs/2611.18674)

## 内容

arXiv:2611.18674v1 Announce Type: new
Abstract: Pose estimation underpins a wide range of automated monitoring workflows in animal behaviour research. Unfortunately, endangered great apes such as chimpanzees suffer a chronic shortage of the type of hand-annotated training data that has made robust pose estimation in humans and other model organisms possible. This paper introduces SynPanZ, a synthetically generated dataset for pose estimation in great apes. Our pipeline renders multi-individual scenes from rigged, behaviourally animated chimpanzee models with randomised poses, lighting conditions, environmental contexts, and camera motion, producing animated RGB videos with per-instance 2D keypoint locations without manual labelling. To test whether synthetic augmentation improves cross-dataset generalisation, four DeepLabCut models are trained under matched settings on data sourced from DeepWild with varying real-to-synthetic augmentation ratios. Models are evaluated on ChimpACT, a visually disjoint zoo dataset. We find that augmenting the DeepWild training data with approximately three times as many synthetic frames nearly doubles instance coverage (12.34% to 22.54%) while maintaining keypoint localisation accuracy on detected individuals (PCK@0.20: 49.71% to 52.25%). Synthetic-only training fails, showing that rendered data complements rather than replaces real annotated data. This work represents a step towards reliable pose estimation for great apes.
