---
title: "Fieldable Low-Light Multi-Task Perception via Foundation-Model-Assisted Domain Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.23626"
tags: ["FAMDA", "低光感知", "域适应"]
---

# Fieldable Low-Light Multi-Task Perception via Foundation-Model-Assisted Domain Adaptation

提出FAMDA框架，用基础模型辅助自训练实现低光多任务感知的域适应，并部署到手持原型。

[阅读原文](https://arxiv.org/abs/2509.23626)

## 内容

arXiv:2509.23626v3 Announce Type: replace
Abstract: Fieldable low-light perception systems require both semantic and geometric scene understanding under severe domain shift and embedded compute constraints. We present FAMDA, a foundation-model-assisted self-training framework for unsupervised domain adaptation (UDA) in multi-task dense prediction. The framework integrates segmentation and depth foundation models into a self-training paradigm to generate high-quality pseudo-labels for the target domain, distilling their generalization capabilities into a single lightweight student network. To connect the method to deployment, we instantiate the adapted student on a compact handheld low-light prototype with DomiNite imaging and Jetson Orin Nano embedded compute. We evaluate on standard synthetic-to-real multi-task UDA benchmarks for comparison with prior work and on our field-collected low-light dataset to validate daytime-to-low-light adaptation in the target application setting. Across these evaluations, the proposed approach achieves strong segmentation and depth accuracy with substantially lower memory use and inference latency than direct foundation-model inference, demonstrating a practical path toward embedded multi-task perception for low-light field systems.
