---
title: "Ego Hands' Last Exam"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05796"
tags: ["EHLE", "手部姿态", "第一视角"]
---

# Ego Hands' Last Exam

发布EHLE第一视角手部标注基准，含3600立体片段与13种困难条件，揭示检测与左右手分配失败。

[阅读原文](https://arxiv.org/abs/2612.05796)

## 内容

arXiv:2612.05796v1 Announce Type: new
Abstract: Hand pose annotations are increasingly generated at scale for egocentric video datasets, yet their quality remains difficult to compare. Whole-video averages can obscure failures in challenging moments, while evaluations using ground-truth hand boxes bypass detection errors. We introduce Ego Hands' Last Exam (EHLE), a benchmark of 3,600 five-second stereo clips spanning 13 hard conditions, with clean and randomly sampled clips for comparison. Reference labels are established through human review and correction of model proposals in both views, with adjudication of disputed left-view hand labels. We evaluate eight hand-detector configurations from seven detector families and nine full annotation pipelines on wearer-hand detection, ownership, left/right assignment and temporal consistency. Finding the correct hands remains a bottleneck for reliable hand estimation. Across the evaluated systems, high detection recall does not ensure correct wearer identification, left/right assignment or temporal continuity. Evaluation by hard condition reveals these distinct failures, which aggregate detection scores alone can obscure. In a blind human study of 600 clips from Lightwheel, GenRobot and Xperience-10M, RopediaXHand-Stereo receives the highest mean annotation-quality rating on all three sources, ahead of Perceptron, EgoHand and the released labels. We release the benchmark, reference annotations, evaluation code, and standardized protocol to support reproducible comparison of current and future systems.
