---
title: "Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05599"
tags: ["STAGER", "全切片图像", "学生状态监督"]
---

# Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning

提出STAGER在整张病理切片交互推理中按学生访问状态给予教师指导，9B智能体宏平均准确率达44.77%。

[阅读原文](https://arxiv.org/abs/2612.05599)

## 内容

arXiv:2612.05599v1 Announce Type: cross
Abstract: Interactive reasoning over gigapixel whole-slide images (WSIs) requires agents to seek visual evidence across vast regions and make decisions through multiple interactions. Training such agents is challenging, as coordinate-based navigation requires models to jointly handle spatial localization and diagnostic reasoning, with localization errors potentially affecting subsequent decisions. Meanwhile, teacher-trajectory imitation provides limited supervision for the states students encounter. We introduce STAGER (Student-state Training with Aligned Guidance for Evidence-Grounded Reasoning), a student-state-aligned training framework that decouples spatial retrieval from agent reasoning through a frozen vision-language retriever. Rather than imitating complete teacher trajectories, STAGER provides guidance from a stronger teacher at student-visited states, followed by outcome-based reinforcement learning. Across five WSI tasks, STAGER's student-state supervision outperforms teacher-trajectory imitation on both 9B and 4B agents. With subsequent GRPO refinement, STAGER achieves up to 44.77% Macro accuracy for a 9B agent (vs. 35.25% untuned), comparable to an unadapted 35B agent (44.99%) under the same retrieval interface. Behavioral and fixed-evidence analyses further suggest that these gains extend beyond evidence selection to more effective reasoning and decision-making from visual observations.
