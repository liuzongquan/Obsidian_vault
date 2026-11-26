---
title: "Lightweight Reasoning Transfer via Chain-of-Thought Vector Projection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34183"
tags: ["CoT向量", "推理迁移", "线性投影"]
---

# Lightweight Reasoning Transfer via Chain-of-Thought Vector Projection

提出两阶段CoT向量投影迁移法，保持师生模型冻结，仅训练线性投影器，在GSM8K与MATH上为学生模型提升10.37至21.98个准确率点。

[阅读原文](https://arxiv.org/abs/2611.34183)

## 内容

arXiv:2611.34183v1 Announce Type: new
Abstract: Transferring reasoning capabilities from large language models to smaller ones often requires extensive teacher supervision or costly student adaptation. We study projected cross-model Chain-of-Thought (CoT) Vector transfer, a two-stage approach that keeps both models frozen. First, we learn a task-level CoT Vector in the teacher using dataset-provided solution traces and final-answer supervision. We then train a lightweight linear projector to map the fixed vector into a smaller student's residual space. Student-side training uses only final-answer cross-entropy on a small subset of task training examples; it requires neither teacher outputs nor intermediate solution traces. We select the student injection layer and intervention scale on a labeled support set and report results on the disjoint remainder of each evaluation split. On GSM8K and MATH, the projected vector improves base students by 10.37-21.98 accuracy points across the evaluated teacher-student settings. On four code-generation benchmarks, the Qwen2.5-7B-Instruct student gains 3.23-4.67 pass@1 points, while the base Qwen2.5-7B student gains up to 9.65 points. These results show that a teacher-side reasoning vector can be reused across smaller students with different residual dimensions through projector-only adaptation.
