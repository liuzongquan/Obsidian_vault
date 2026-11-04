---
title: "PAT: A Personality-Driven Augmentation and Transfer Learning Framework for Depression Detection on Social Media"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.15044"
tags: ["PAT", "抑郁检测", "对比学习"]
---

# PAT: A Personality-Driven Augmentation and Transfer Learning Framework for Depression Detection on Social Media

提出人格驱动增强与迁移框架，用LLM数据增强和对比学习检测社交媒体抑郁。

[阅读原文](https://arxiv.org/abs/2610.15044)

## 内容

arXiv:2610.15044v2 Announce Type: replace
Abstract: Depression is a prevalent mental disorder that affects millions worldwide, with early detection crucial for effective intervention. While exist?ing methods have achieved promising results in automated depression detection, they face two key limitations: (1) noise in post screening: symptom-based semantic screening is easily misled by superficial lexical patterns, thereby introducing false-positive posts; (2) weak op?timization of the post encoder: relying solely on coarse user-level supervision signals pre?vents models from capturing depressive cues within individual posts. To address these limita?tions, we propose PAT, a Personality-driven Augmentation and Transfer learning frame?work. In the first phase, PAT optimizes a post?level encoder via a fine-grained contrastive learning objective, utilizing LLM-based data augmentation driven by classic personality the?ories to alleviate data scarcity. In the second phase, the trained post-level scorer is deployed for high-quality post filtering, while its en?coder parameters are seamlessly transferred for user-level tasks. Extensive experiments demon?strate that PAT significantly outperforms exist?ing methods. Furthermore, PAT delivers multi?granular interpretability by tracing post-level mental-state trajectories and highlighting key symptoms, thereby offering reliable diagnostic evidence for clinical practice.
