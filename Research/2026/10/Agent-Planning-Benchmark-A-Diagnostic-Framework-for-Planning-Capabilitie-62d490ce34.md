---
title: "Agent Planning Benchmark: A Diagnostic Framework for Planning Capabilities in LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04874"
tags: ["APB基准", "规划诊断", "多模态"]
---

# Agent Planning Benchmark: A Diagnostic Framework for Planning Capabilities in LLM Agents

提出APB规划诊断基准，含22领域4209个多模态用例，揭示12个MLLM在长程规划与工具噪声鲁棒性上的系统弱点。

[阅读原文](https://arxiv.org/abs/2606.04874)

## 内容

arXiv:2606.04874v4 Announce Type: replace
Abstract: Planning is central to LLM agents: before acting, an agent must decompose goals, select tools, reason over constraints, and decide when a task is infeasible. Yet existing agent evaluations often report only end-to-end success, making it difficult to determine whether failures stem from planning or execution. We introduce Agent Planning Benchmark (APB), a planning-specific diagnostic benchmark with 4,209 multimodal cases across 22 domains and five settings, covering holistic planning, feedback-conditioned step-wise planning, and robustness under extraneous tools, broken tools, and unsolvable tasks. Across 12 MLLMs, APB reveals systematic weaknesses in long-horizon planning, tool-noise robustness, calibrated refusal, and inference-time refinement. We further validate APB on 200 ToolSandbox tasks and 200 $\tau^2$-bench tasks, where APB-guided refinement consistently improves plan correctness, plan grade, and downstream execution metrics across three representative models. APB thus serves as an upstream diagnostic complement to execution benchmarks. The APB benchmark and code are available in \href{https://github.com/Mikivishy/AgentPlanningBenchmark}{this URL}.
