---
title: "AgentPerturb: Evaluating LLM Agent Robustness under Controlled Interaction Perturbations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21624"
tags: ["AgentPerturb", "鲁棒性基准", "交互扰动"]
---

# AgentPerturb: Evaluating LLM Agent Robustness under Controlled Interaction Perturbations

提出AgentPerturb框架，在APEX-Agents与Toolathlon上系统评估LLM智能体对交互扰动的鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.21624)

## 内容

arXiv:2610.21624v2 Announce Type: replace
Abstract: Real-world tasks are often complex and noisy, posing substantial challenges for LLM agents. Yet existing evaluations lack a systematic framework for jointly characterizing potential perturbation targets and types. We use this two-dimensional view to conduct a unified study that quantifies the robustness of current frontier models, traces the mechanisms behind perturbation-induced failures, and draws implications for robustness-oriented training. Through controlled evaluations on APEX-Agents and Toolathlon, we find that perturbations consistently degrade performance, while the dominant vulnerabilities vary across task environments. Trajectory-level analysis reveals that agents rarely recognize altered inputs and often propagate corrupted information without verification. A focused cost analysis further shows that successful perturbed trajectories can require substantially more computation. These findings motivate training objectives that cover diverse forms of noise and reward verification, uncertainty awareness, and recovery. We provide a rigorous benchmark-construction pipeline. Code and data will be released at https://github.com/xuyj233/AgentPerturb.
