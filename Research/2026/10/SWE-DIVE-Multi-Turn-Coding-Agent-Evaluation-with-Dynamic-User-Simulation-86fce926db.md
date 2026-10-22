---
title: "SWE-DIVE: Multi-Turn Coding Agent Evaluation with Dynamic User Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30047"
tags: ["SWE-DIVE", "多轮评测", "用户模拟"]
---

# SWE-DIVE: Multi-Turn Coding Agent Evaluation with Dynamic User Simulation

SWE-DIVE用行为多样的用户模拟器与对话校验器，评测编码智能体的多轮真实交互能力。

[阅读原文](https://arxiv.org/abs/2610.30047)

## 内容

arXiv:2610.30047v1 Announce Type: cross
Abstract: Coding agents are typically evaluated using one-shot, well-formulated prompts. Benchmarks such as SWE-bench use existing GitHub issues as input for a coding agent and evaluate whether the agent successfully solves the task. However, in real-world use cases, prompts are often not as well-formulated or structured as existing GitHub issues. Additionally, a coding agent session is not limited to a single prompt; it typically involves a multi-turn interaction in which the user iteratively adds new tasks and requirements that the agent must fulfill.
To benchmark these abilities, we developed SWE-DIVE, a dynamic, interactive validation and evaluation framework for benchmarking coding agents in a multi-turn environment. To achieve this, we introduce a user simulator that can simulate different behavioral patterns and communicate with the coding agent. We also introduce a conversation validator that evaluates the user simulator's outputs to determine whether they fulfill the initial requirements and guide the agent toward successfully solving the task. The entire framework is embedded in a Harbor environment, which orchestrates the coding agent, user simulator, and conversation validator, and executes the test environment to determine whether the agent successfully solves the task. Our results and source code are available in our GitHub repository (https://github.com/lorenzbrehme/swe-dive\_usersim).
