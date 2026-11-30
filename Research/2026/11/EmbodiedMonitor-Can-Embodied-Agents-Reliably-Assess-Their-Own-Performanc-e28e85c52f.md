---
title: "EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37053"
tags: ["EmbodiedMonitor", "自我评估", "具身智能体"]
---

# EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?

发布EmbodiedMonitor基准，覆盖39个场景4万余任务实例评测具身智能体执行前中后的自我评估，发现前沿模型普遍高估进度且过度自信。

[阅读原文](https://arxiv.org/abs/2611.37053)

## 内容

arXiv:2611.37053v1 Announce Type: new
Abstract: Appropriate trust in human-robot collaboration depends on embodied agents' ability to assess their own performance accurately and communicate uncertainty reliably. The dynamic nature of embodied tasks and the uncertainty of execution outcomes require self-assessment throughout the entire execution process: agents must continually judge current progress, recognize the effects of individual actions, and update their expectations of the final outcome accordingly. We introduce EmbodiedMonitor, a benchmark for self-monitoring before, during, and after task execution. The benchmark spans 39 high-fidelity indoor scenes, 152 object categories, and 41,321 task instances across four levels, incorporating controlled perturbations such as action failures and state disruptions. Along the same execution trajectory, the benchmark precisely aligns four core types of self-assessment across the pre-execution, online, and post-execution stages (current-progress judgments, process-change judgments, final-outcome forecasts, and post-execution retrospective assessments) with the underlying environmental ground truth, jointly evaluating judgment accuracy and confidence calibration. Closed-loop evaluation of eight widely used multimodal models reveals that, while current frontier models exhibit some self-assessment capabilities, progress overestimation, overconfidence, false progress reports, and missed regressions remain widespread. These findings indicate that current models cannot yet support reliable trust calibration in human-robot collaboration. EmbodiedMonitor provides a standardized benchmark and empirical evidence for systematically diagnosing the reliability limits of embodied self-assessment and advancing reliable self-monitoring methods.
