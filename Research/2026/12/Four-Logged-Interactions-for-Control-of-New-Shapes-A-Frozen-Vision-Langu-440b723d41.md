---
title: "Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41017"
tags: ["PREP", "冻结VLM", "物体控制"]
---

# Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models

研究冻结VLM利用四次记录交互控制新物体，PREP将成功率从12.9%提升至65.4%。

[阅读原文](https://arxiv.org/abs/2611.41017)

## 内容

arXiv:2611.41017v1 Announce Type: new
Abstract: We study how a frozen vision-language model uses a small record of physical experience to control objects beyond those in the record. PREP turns four logged action sequences into forecasting exchanges with outcome feedback, freezes the transcript, and reuses it for direct goal-image control. On 350 PushObj episodes, adding this record to Claude Opus 5.5 raises success from 12.9% to 65.4%, with unchanged weights and control queries. On three shapes excluded from task-specific data, success reaches 62.7%, versus 14.7-28.7% for DINO-WM, LeWM, and JEPA-WM trained on 20,000 trajectories. The strongest world model remains competitive on training shapes: 63.0% versus PREP's 67.5%. Thus useful control already emerges from logged transitions, with the full practice record performing best. A seven-photograph instantiation on a Franka arm achieves 10/20 successes versus 7/20 without the record and 11/20 for V-JEPA 2-AC; identical-input replay localizes the benefit to lateral action commands.
