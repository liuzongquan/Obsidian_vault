---
title: "Self-Improving Agents with World Model Predictive Paths"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28945"
tags: ["世界模型", "MPPI", "自改进智能体"]
---

# Self-Improving Agents with World Model Predictive Paths

结合多分支预测与世界模型经验记忆，让LLM智能体在测试时自我改进决策。

[阅读原文](https://arxiv.org/abs/2610.28945)

## 内容

arXiv:2610.28945v1 Announce Type: new
Abstract: Large language model (LLM) agents are increasingly expected to interact with environments and improve their decisions during deployment. However, how anticipating future outcomes and drawing on accumulated interaction experience can jointly support decision-making remains underexplored. We propose a test-time framework, inspired by Model Predictive Path Integral (MPPI) control, that combines multi-branch predictive analysis with experience-based adaptation. At each step, the agent proposes multiple candidate actions and imagines their outcomes with a world model, so that alternatives can be compared without being executed in the environment. Since language environments provide neither explicit dynamics nor costs, the predicted outcomes are evaluated for task progress and risk, and MPPI-style weights over the resulting costs guide the final decision. A dual-branch experience memory enables self-improvement: the planner branch refines candidate generation and action selection, while the world model branch improves next-observation prediction. Experiments on ALFWorld and ScienceWorld across three backbones demonstrate the strong overall performance of our method and the effectiveness of experience-guided predictive control. Our code will be made publicly available.
