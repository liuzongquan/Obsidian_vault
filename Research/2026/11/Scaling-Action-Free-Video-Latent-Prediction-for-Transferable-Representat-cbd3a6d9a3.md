---
title: "Scaling Action-Free Video Latent Prediction for Transferable Representations in End-to-End Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02853"
tags: ["ScaleDrive", "无动作预训练", "端到端驾驶"]
---

# Scaling Action-Free Video Latent Prediction for Transferable Representations in End-to-End Autonomous Driving

用大规模互联网行车视频做无动作潜变量预测预训练，冻结编码器即可提升多种端到端规划策略。

[阅读原文](https://arxiv.org/abs/2611.02853)

## 内容

arXiv:2611.02853v1 Announce Type: new
Abstract: End-to-end autonomous driving policies require effective visual representations that capture both spatial scene structure and temporal dynamics. Video latent prediction has emerged as an effective paradigm for learning spatiotemporal visual representations, yet it remains unclear whether scaling this objective with action-free driving videos can yield representations that benefit end-to-end planning. We study action-free video latent prediction as a scalable pretraining objective and introduce ScaleDrive, a driving-oriented framework pretrained exclusively on large-scale internet open-world driving videos, without action annotations or benchmark-specific data. We keep the pretrained video encoder frozen during downstream end-to-end planning training to isolate the transferability of representations learned from internet driving videos. Ego-motion and depth probes show that scaling action-free video pretraining progressively strengthens the temporal and geometric information encoded in the frozen representation. We systematically study the visual representation transfer across different end-to-end driving policies and closed-loop benchmarks, where ScaleDrive consistently improves downstream performance and demonstrates that scaling action-free video latent prediction yields representations that generalize across both planning policy architectures and evaluation scenarios and protocols.
