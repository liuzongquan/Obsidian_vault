---
title: "Error-driven Data-efficient Large Multimodal Model Tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2412.15652"
tags: ["多模态微调", "误差驱动", "数据高效"]
---

# Error-driven Data-efficient Large Multimodal Model Tuning

论文提出误差驱动的大多模态模型高效微调框架，由教师模型定位学生错误步骤并检索针对性样本，七个任务平均提升10.3%。

[阅读原文](https://arxiv.org/abs/2412.15652)

## 内容

arXiv:2412.15652v2 Announce Type: replace
Abstract: Large Multimodal Models (LMMs) have demonstrated impressive performance across numerous academic benchmarks. However, fine-tuning still remains essential to achieve satisfactory performance on downstream tasks, while the task-specific tuning samples are usually not readily available or expensive and time-consuming to obtain. To address this, we propose an error-driven data-efficient tuning framework that aims to efficiently adapt generic LMMs to newly emerging tasks without requiring extensive task-specific training samples. In our approach, a generic LMM, acting as a student model, is first evaluated on a small validation set of the target task, and then a more powerful model, acting as a teacher model, identifies the erroneous steps within the student model's reasoning steps and analyzes its capability gaps from fully addressing the target task. Based on these gaps, targeted training samples are further retrieved from existing task-agnostic datasets to tune the student model and tailor it to the target task. We perform extensive experiments across three different training data scales and seven tasks, demonstrating that our training paradigm significantly and efficiently improves LMM's performance on downstream tasks, achieving an average performance boost of 10.3%.
