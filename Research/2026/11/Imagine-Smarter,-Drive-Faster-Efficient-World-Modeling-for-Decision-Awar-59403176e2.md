---
title: "Imagine Smarter, Drive Faster: Efficient World Modeling for Decision-Aware Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28779"
tags: ["FastWorld", "世界模型", "自动驾驶规划"]
---

# Imagine Smarter, Drive Faster: Efficient World Modeling for Decision-Aware Autonomous Driving

提出轻量世界模型FastWorld，在NAVSIMv1上以单张4090达92.2 PDMS、132FPS，无需教师蒸馏。

[阅读原文](https://arxiv.org/abs/2611.28779)

## 内容

arXiv:2611.28779v1 Announce Type: new
Abstract: World models hold great promise for autonomous driving planning, yet their ability to imagine the future often comes at a formidable computational cost. Efficiency efforts, such as knowledge distillation and domain-specific pre-training, often shift this burden to costly teachers or training pipelines, leaving lightweight world modeling an open challenge. We introduce FastWorld, a natively lightweight world-model framework for efficient autonomous driving planning. FastWorld reduces computation through compact scene representations, short-horizon action-conditioned prediction, and selective candidate verification and score refinement. These designs support efficient future-informed planning without teacher distillation or additional domain-specific pre-training. On NAVSIMv1, FastWorld achieves 92.2 PDMS at 132 FPS on a single 4090 GPU. It also achieves 89.4 EPDMS on NAVSIMv2 and an average L2 of 0.40 over 3 seconds at 17 FPS on nuScenes. Code and models can be found at https://github.com/MoyangSensei/FastWorld.
