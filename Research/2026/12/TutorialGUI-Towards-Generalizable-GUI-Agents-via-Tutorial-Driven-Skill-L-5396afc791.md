---
title: "TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41263"
tags: ["TutorialGUI", "GUI智能体", "教程驱动"]
---

# TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning

提出TutorialGUI将官方教程转为可复用技能，在6个ScienceBoard应用上平均提升19.45个百分点。

[阅读原文](https://arxiv.org/abs/2611.41263)

## 内容

arXiv:2611.41263v1 Announce Type: new
Abstract: GUI agents have made rapid progress in operating general-purpose software, yet they struggle to generalize to unfamiliar specialized applications due to limited application-specific knowledge and operational experience. Collecting data and fine-tuning agents for each application is costly and difficult to scale to long-tail applications. Official tutorials provide a readily available source of domain knowledge and procedural guidance, but they are human-oriented and cover only a subset of application capabilities. To address these limitations, we introduce TutorialGUI, a training-free framework that transforms official tutorials into executable, reusable skills for GUI agents through an iterative Replay-Exploration loop. Starting from tutorial-derived candidate skills, Replay completes and refines their procedures through real GUI execution and verifies whether they achieve the intended effects. Exploration builds on verified anchor skills to discover new candidate skills via three exploration directions: forward, backward, and lateral. The Replay-Exploration loop can run multiple iterations, progressively extending skills beyond the original tutorials. The resulting skills and associated Knowledge Cards can be retrieved and reused by different GUI agents without updating the model parameters. On six ScienceBoard applications, multimodal TutorialGUI improves task success by an average of 19.45 percentage points across three executor models over the same models without tutorial resources (Vanilla). These results support tutorial-driven skill learning as an effective approach to improving GUI agents' generalization to specialized applications without per-application fine-tuning.
