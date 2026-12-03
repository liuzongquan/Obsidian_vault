---
title: "From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03548"
tags: ["W2P", "任务状态模型", "具身决策"]
---

# From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making

W2P把任务进度建成指令条件隐动态过程并做双证据融合，在CVDN、R2R等基准达SOTA。

[阅读原文](https://arxiv.org/abs/2612.03548)

## 内容

arXiv:2612.03548v1 Announce Type: new
Abstract: Long-horizon embodied tasks require effective action selection and reliable task-completion assessment. Existing methods based on multimodal large language models (MLLMs) make decisions from instructions and interaction histories, but typically lack explicit modeling of task-progress dynamics, limiting reliable completion assessment and termination. Environment-centric world models predict environmental changes, yet environmental dynamics are not equivalent to task progress, and such predictions alone are insufficient to determine task completion. To this end, we propose World Dynamics to Task Progress (W2P), a task-state-driven framework for reliable embodied decision-making. We formulate task progress as an instruction-conditioned latent dynamical process driven by observations and executed actions. A Task-State World Model maintains an evolving task state and predicts subsequent states conditioned on actions, providing temporal evidence for completion assessment and action selection. To combine this evidence with current scene semantics, we introduce a Dual-Evidence Decision Fusion module that injects task-state evidence into MLLM representations and fuses the two sources using differentiated strategies for termination decisions and candidate action selection. We further introduce Trajectory-Guided Curriculum Learning, which first learns from successful and never-complete trajectories, then emphasizes missed stopping opportunities, and finally jointly optimizes action selection and decision fusion. Experiments demonstrate state-of-the-art performance on CVDN, R2R, REVERIE, and ScanQA, as well as generalization gains on EmbodiedBench and VSI-Bench.
