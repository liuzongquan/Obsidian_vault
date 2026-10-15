---
title: "Task-Aligned Stability Analysis of Vision-Language Models for Autonomous Driving Hazard Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.11889"
tags: ["VLM鲁棒性", "危险检测", "自动驾驶"]
---

# Task-Aligned Stability Analysis of Vision-Language Models for Autonomous Driving Hazard Detection

研究自动驾驶VLM危险检测的任务对齐稳定性，发现嵌入漂移不能可靠预测危险分数变化且失败方向不对称。

[阅读原文](https://arxiv.org/abs/2606.11889)

## 内容

arXiv:2606.11889v2 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) are increasingly used for scene understanding in autonomous driving, but robustness analysis often relies on task-agnostic embedding stability alone. We study whether corruption-induced embedding drift predicts changes in a task-aligned hazard score derived from CLIP image-text similarities. Using controlled corruptions on BDD100K road scenes, we compare embedding drift against margin drift, defined as the change in hazard score under perturbation. The relationship is highly corruption-dependent: some families exhibit strong coupling between representation drift and decision drift, while others induce hazardous decision instability despite relatively modest embedding change. Furthermore, corruption families differ in failure direction: most suppress hazard detections via false negatives, while occlusion instead triggers false alarms, suggesting that benchmark design should account for asymmetric failure modes, not just overall instability rates. These results suggest that robustness benchmarks should include task-aligned stability measures in addition to embedding-level perturbation statistics.
