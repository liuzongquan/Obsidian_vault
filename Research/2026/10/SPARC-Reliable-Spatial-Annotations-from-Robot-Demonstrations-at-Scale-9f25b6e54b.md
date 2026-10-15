---
title: "SPARC: Reliable Spatial Annotations from Robot Demonstrations at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.13497"
tags: ["SPARC", "空间标注", "机器人演示"]
---

# SPARC: Reliable Spatial Annotations from Robot Demonstrations at Scale

论文提出SPARC，从机器人演示中自动生成结构化空间标注并给出可靠性分数，在高精度点保留三倍样本并提升物体定位。

[阅读原文](https://arxiv.org/abs/2606.13497)

## 内容

arXiv:2606.13497v2 Announce Type: replace-cross
Abstract: This work introduces Spatial Annotations from Robot Demonstrations with Reliability Calibration (SPARC), a risk-aware framework that automatically labels robot demonstrations with structured spatial annotations and assigns each annotation a reliability score. Structured spatial annotations, such as bounding boxes, object trajectories, and manipulation phase labels, benefit a broad range of robotics applications from training grounded robot policies and embodied foundation models to motion planning and hierarchical task composition. Existing automated pipelines generate such annotations at scale but provide no reliable quality signal: detector confidence is poorly calibrated for annotation correctness, forcing a choice between accepting noisy labels or discarding useful samples. In contrast to existing automated pipelines, SPARC leverages the spatio-temporal structure inherent to robot tasks to generate a reliability signal, reducing noisy labels and retaining more useful samples. We further introduce Interaction-Aware Bench (IA-Bench), a benchmark that measures model accuracy in grounding the locations of interacted objects in robot demonstrations. On 1.7k human-annotated demonstrations spanning diverse embodiments and scenarios, SPARC significantly outperforms detection-only baselines in localization accuracy while retaining three times more samples at high-precision operating points. Our experiments demonstrate that models finetuned on our annotations achieve state-of-the-art results on object-grounding and pointing benchmarks among similarly sized models, while remaining competitive on broader spatial-reasoning suites without manually verified or annotated training data. Furthermore, policies trained on SPARC-generated annotations outperform baselines in cluttered, visually ambiguous real-world scenes. Code, data, and models are available at intuitive-robots.github.io/sparc-labeling.
