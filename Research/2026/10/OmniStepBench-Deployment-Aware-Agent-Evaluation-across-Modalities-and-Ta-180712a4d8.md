---
title: "OmniStepBench: Deployment-Aware Agent Evaluation across Modalities and Task Complexity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.06059"
tags: ["OmniStepBench", "智能体评估", "多模态"]
---

# OmniStepBench: Deployment-Aware Agent Evaluation across Modalities and Task Complexity

提出面向部署的智能体评估基准OmniStepBench，含233任务与9218次运行，揭示排名随工作负载变化及文本与多模态任务的准确率-成本权衡。

[阅读原文](https://arxiv.org/abs/2609.06059)

## 内容

arXiv:2609.06059v2 Announce Type: replace
Abstract: As large language models evolve from question-answering systems into general-purpose agents, evaluation must move beyond static answer correctness to assess multimodal perception, multi-step execution, tool use, and artifact delivery. However, existing benchmarks are often tied to specific task types, execution environments, or scoring protocols, limiting their comparability, interpretability, and reliability for deployment decisions. We introduce \textbf{OmniStepBench}, a benchmark for deployment-aware agent evaluation across modalities and task complexity. Built on a shared OpenClaw execution environment, OmniStepBench organizes 233 tasks selected and adapted from 22 source benchmarks into a $2\times3$ workload matrix defined by input modality and execution form, and evaluates them under a unified contract-based protocol with evidence-based score auditing. We evaluate 30 commercial API models and 12 locally deployed open-weight models (42 models in total) over 9{,}218 applicable model--task runs, reporting accuracy and token consumption alongside reference costs for API models. Results show workload-dependent rankings, distinct accuracy--cost trade-offs between text and multimodal tasks, and competitive but weaker overall performance from local models. These findings support deployment decisions based on workload profiles, deployment mode, and accuracy--cost trade-offs rather than a single aggregate score.
