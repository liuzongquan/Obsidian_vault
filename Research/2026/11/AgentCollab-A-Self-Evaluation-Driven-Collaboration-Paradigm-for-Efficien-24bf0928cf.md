---
title: "AgentCollab: A Self-Evaluation-Driven Collaboration Paradigm for Efficient LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.26034"
tags: ["AgentCollab", "自评估协作", "推理升级"]
---

# AgentCollab: A Self-Evaluation-Driven Collaboration Paradigm for Efficient LLM Agents

提出用智能体自我反思信号决定是否升级到更强模型的协作推理框架，改善准确率与效率的帕累托前沿。

[阅读原文](https://arxiv.org/abs/2603.26034)

## 内容

arXiv:2603.26034v2 Announce Type: replace
Abstract: Autonomous agents powered by large language models (LLMs) perform complex tasks through long-horizon reasoning and tool interaction, where a fundamental trade-off arises between execution efficiency and reasoning robustness. Models at different capability-cost levels offer complementary advantages: lower-cost models enable fast execution but may struggle on difficult reasoning segments, while stronger models provide more robust reasoning at higher computational cost. We present AgentCollab, a self-driven collaborative inference framework that dynamically coordinates models with different reasoning capacities during agent execution. Instead of relying on external routing modules, the framework uses the agent's own self-reflection signal to determine whether the current reasoning trajectory is making meaningful progress, and escalates control to a stronger reasoning tier only when necessary. To further stabilize long-horizon execution, we introduce a difficulty-aware cumulative escalation strategy that allocates additional reasoning budget based on recent failure signals. In our experiments, we instantiate this framework using a two-level small-large model setting. Experiments on diverse multi-step agent benchmarks show that AgentCollab consistently improves the accuracy-efficiency Pareto frontier of LLM agents. The code is available at https://github.com/SparkEngineAI/AgentFlashInfer.
