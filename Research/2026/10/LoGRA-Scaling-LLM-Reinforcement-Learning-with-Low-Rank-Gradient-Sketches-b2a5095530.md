---
title: "LoGRA: Scaling LLM Reinforcement Learning with Low-Rank Gradient Sketches"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06647"
tags: ["LoGRA", "低秩梯度", "RL显存"]
---

# LoGRA: Scaling LLM Reinforcement Learning with Low-Rank Gradient Sketches

提出LoGRA低秩梯度草图加预测KL步长控制，RL训练平均显存降低45.7%，单节点可训27B。

[阅读原文](https://arxiv.org/abs/2610.06647)

## 内容

arXiv:2610.06647v3 Announce Type: replace
Abstract: Reinforcement learning has greatly advanced the capabilities of large language models, but its memory demands remain a barrier to broader adoption. We introduce LoGRA, an approach to RL post-training that reduces memory by retaining useful learning signals in low-rank gradient sketches. These compact representations support both model updates and efficient policy synchronization. To prevent overly large updates from disrupting learning, we complement gradient compression with predicted-KL step control, which estimates policy changes before applying each update and adjusts its magnitude accordingly. With all techniques combined, LoGRA reduces average training memory usage by up to 45.7% across reasoning tasks without compromising performance. It also enables stable training of a 27B-parameter model for over 1,100 steps on a single eight-GPU node, where dense Adam runs out of memory, making previously memory-infeasible RL training practical. Code is available in the \href{https://github.com/skzhang1/labs-molt/tree/logra/examples/scripts/logra}{Molt library}.
