---
title: "SurgEye: Instruction Tuning-Free Perception-Reasoning Framework for Surgical Scene Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04012"
tags: ["SurgEye", "手术场景", "智能体推理"]
---

# SurgEye: Instruction Tuning-Free Perception-Reasoning Framework for Surgical Scene Understanding

提出免指令微调的手术场景感知推理框架，用路由多任务感知和智能体组合推理。

[阅读原文](https://arxiv.org/abs/2611.04012)

## 内容

arXiv:2611.04012v1 Announce Type: new
Abstract: Surgical scene understanding is pivotal for computer-assisted intervention, yet demands compositional reasoning across instruments, anatomy, and workflow. Existing surgical vision-language models rely on instruction tuning with large-scale question-answer pairs, entailing laborious data curation and costly retraining. To bridge this gap, we propose SurgEye, a perception-reasoning framework that grounds reasoning in a vision foundation model without instruction tuning. Specifically, we devise Routed Multi-Task Perception (RMP) that routes the vision foundation model through task-specific pathways learned from public perception labels, producing spatial and temporal evidence. We further introduce Agentic Compositional Reasoning (ACR) that employs a frozen large language model to coordinate RMP specialists and temporal memory as callable tools, composing evidence across tasks and time into grounded answers. Moreover, we construct SurgEye-Bench spanning eight surgical procedures, pairing each question with perception labels for verifiable evaluation. Extensive experiments demonstrate that SurgEye outperforms state-of-the-arts in surgical reasoning. The source code will be available.
