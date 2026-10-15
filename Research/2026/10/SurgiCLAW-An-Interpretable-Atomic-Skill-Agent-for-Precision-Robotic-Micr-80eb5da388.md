---
title: "SurgiCLAW: An Interpretable Atomic-Skill Agent for Precision Robotic Micromanipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15766"
tags: ["SurgiCLAW", "手术机器人", "原子技能"]
---

# SurgiCLAW: An Interpretable Atomic-Skill Agent for Precision Robotic Micromanipulation

提出分层技能框架SurgiCLAW，技能选择准确率94.6%，50次真实机器人植入试验任务成功率88.0%。

[阅读原文](https://arxiv.org/abs/2610.15766)

## 内容

arXiv:2610.15766v1 Announce Type: cross
Abstract: Recent multimodal large language models (MLLMs) and vision--language--action models have provided robots with new capabilities for long-horizon task understanding and planning. In surgical robotics, however, end-to-end prediction of low-level actions remains limited by insufficient precision, opaque decisions, and scarce data. This paper presents SurgiCLAW, a hierarchical skill-based framework for precision surgical manipulation. SurgiCLAW confines an MLLM to intraoperative visual understanding, structured explanation, and atomic surgical-skill selection, while delegating physical execution to verifiable deterministic control programs. For brain--machine-interface implantation, a representative high-precision surgical task, we construct a state-to-skill invocation dataset and expand it through visual and state perturbations. The model first learns structured skill invocation through supervised fine-tuning and is then optimized using three rewards for action correctness, operation prerequisites, and format validity, improving action selection, operational safety, and output parseability. We evaluate subtask success, offline model comparison, real-robot performance, and ablations. On a fixed test set, SurgiCLAW achieves 94.6% skill-selection accuracy and 93.0% macro-averaged F1 (Macro-F1). Across 50 closed-loop real-robot implantation trials, it achieves an 88.0% task success rate.
