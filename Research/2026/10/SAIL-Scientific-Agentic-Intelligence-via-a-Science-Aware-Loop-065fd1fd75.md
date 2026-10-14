---
title: "SAIL: Scientific Agentic Intelligence via a Science-Aware Loop"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11451"
tags: ["SAIL", "科研智能体", "3B激活"]
---

# SAIL: Scientific Agentic Intelligence via a Science-Aware Loop

发布35B总参3B激活的科研智能体模型SAIL，经科学感知循环迭代训练。

[阅读原文](https://arxiv.org/abs/2610.11451)

## 内容

arXiv:2610.11451v2 Announce Type: replace
Abstract: We introduce SAIL, an open model with 35B total and 3B active parameters for literature research, scientific coding, and multi-step research workflows. SAIL is developed through a science-aware improvement loop: agents built on frontier AI models analyze its task failures and construct training tasks that address the underlying capability gaps. The diagnosis examines search and evidence selection in literature tasks, scientific assumptions and reasoning in coding, and planning and revision in longer investigations. The agents draw on paper collections and scientific code repositories to build problems, interaction trajectories, and executable tasks with the required environments and tools. We repeat this loop over multiple development cycles and train SAIL through supervised fine-tuning, specialist training, multi-teacher on-policy distillation, and agentic reinforcement learning. SAIL achieves competitive performance across scientific research tasks with substantially fewer parameters than leading open-weight models.
