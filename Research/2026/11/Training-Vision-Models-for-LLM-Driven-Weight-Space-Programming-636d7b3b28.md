---
title: "Training Vision Models for LLM-Driven Weight-Space Programming"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26408"
tags: ["权重空间编程", "ERT训练", "视觉模型"]
---

# Training Vision Models for LLM-Driven Weight-Space Programming

构建LLM权重空间编程视觉模型基准，含2600余次编辑，提出Edit-Ready训练显著提升编辑成功率。

[阅读原文](https://arxiv.org/abs/2611.26408)

## 内容

arXiv:2611.26408v1 Announce Type: new
Abstract: It has been demonstrated that, in certain settings, large language models can perform weight-space programming to directly modify the weights of neural networks. However, it is unknown how dedicated training of these networks can contribute to the successes of weight-space programming. We present a benchmark of LLM-driven weight-space programming on vision models, in which five LLMs edit convolutional networks and vision transformers on relabeling and error-correction tasks on Waterbirds, CIFAR-100, PACS and Entity-30. We report more than 2,600 such edit processes, whereby each edit is scored on held-out images for success, side effects and accuracy loss. We compare standard training with label smoothing, gradient-based editable training, and our Edit-Ready Training (ERT), a novel method that rehearses the direct, closed-form weight edits LLMs perform. We show that preparing networks for editing raises the success of LLM edits substantially where standard networks are hard to edit. ERT further achieves the highest mean score for GPT-6 Astra and Claude Opus 5.5 across all evaluated baselines. We will release our LLM testing framework alongside all tasks, editing trajectories and scores. Project page: https://viscom.uni-ulm.de/wsp
