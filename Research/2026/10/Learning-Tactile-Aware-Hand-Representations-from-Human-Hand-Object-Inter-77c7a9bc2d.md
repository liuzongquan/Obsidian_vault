---
title: "Learning Tactile-Aware Hand Representations from Human Hand-Object Interaction Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27995"
tags: ["HuTact", "触觉表征", "人手物交互"]
---

# Learning Tactile-Aware Hand Representations from Human Hand-Object Interaction Data

提出HuTact，用大规模人手物交互数据预训练触觉感知手部表征，仅用25%标注数据即在抓取预测上取得88.26% Macro-F1，接近全量标注从头训练。

[阅读原文](https://arxiv.org/abs/2610.27995)

## 内容

arXiv:2610.27995v1 Announce Type: cross
Abstract: Tactile representation learning for dexterous manipulation often requires substantial robot-side data collection, limiting its scalability across different hands and sensors. We explore whether large-scale human hand-object interaction (HOI) data can provide a useful prior for robotic tactile learning. To this end, we propose HuTact, a framework that pretrains tactile-aware hand representations from human HOI data without requiring real tactile signals during pretraining. HuTact transfers the interaction structure learned from human hand motions to robotic tactile observations and can be further adapted with a small amount of unlabeled robot interaction data. We evaluate HuTact on tactile perception and manipulation tasks, including grasp prediction, slip detection, object classification, and tactile-conditioned policy learning. Across these tasks, human HOI pretraining improves data efficiency and provides a strong initialization for downstream learning. Notably, with HOI pretraining followed by midtraining on unlabeled robot play data, HuTact achieves 88.26% Macro-F1 on grasp prediction using only 25\% of the labeled downstream data, comparable to training from scratch on the full labeled dataset (88.23%). These results suggest that human interaction data can serve as a scalable complementary source for robotic tactile representation learning.
