---
title: "Observing Quietly, Assisting Precisely: Detecting Personal Items based on Video Observation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39315"
tags: ["个人物品检测", "视频观察", "记忆库"]
---

# Observing Quietly, Assisting Precisely: Detecting Personal Items based on Video Observation

提出个人物品检测任务与VOPID数据集，模块化记忆库管线将基础模型检测表现从4.0 mAP提升到30.3 mAP。

[阅读原文](https://arxiv.org/abs/2611.39315)

## 内容

arXiv:2611.39315v1 Announce Type: cross
Abstract: An emerging capability for visual systems is observing users' daily lives to help locate misplaced personal items. We formalize this task as Personal Item Detection (PID). Given unlabeled daily-life reference videos, PID algorithms detect individual users and their personal items to help users detect target items in cluttered environments based on fuzzy, user-friendly, natural-language (FUN) queries, e.g., "where is my wallet?" asked by Sophie, who is one of multiple users. To support this research, we introduce Video Observation for PID (VOPID), a dataset featuring daily interaction videos alongside challenging test images of personal items in complex scenes. PID presents three key challenges: (1) identifying multiple users and inferring object ownership from unconstrained videos, (2) memory bank design to store mined knowledge, and (3) performing cross-modal matching between FUN queries and the stored knowledge. To address these challenges, we propose a modular pipeline centered on a memory bank, allowing evaluation of both classic computer vision methods and modern foundation models for object detection, tracking, and matching. Extensive experiments reveal critical limitations of modern AI agents, which achieve only 4.0 mAP; however, strategically integrating foundation models within the modular pipeline boosts the performance to 30.3 mAP. The results establish strong baselines and outline future research directions.
