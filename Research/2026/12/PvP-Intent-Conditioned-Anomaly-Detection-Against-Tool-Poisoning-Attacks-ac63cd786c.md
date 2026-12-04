---
title: "PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05593"
tags: ["工具投毒", "异常检测", "Plan-and-Act"]
---

# PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI

提出首个面向智能体规划阶段的上下文异常检测方法，在工具投毒攻击下TPR达91.7%、FPR仅5.1%。

[阅读原文](https://arxiv.org/abs/2612.05593)

## 内容

arXiv:2612.05593v1 Announce Type: cross
Abstract: Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent isolation patterns trust metadata during plan creation, and attack detection methods need access to model weights.
To improve the detection of tool poisoning attacks, this work introduces the first contextual anomaly detection approach for agentic AI planning by building on the Plan-then-Execute (Plan-and-Act) pattern, which separates task planning from its step-by-step execution. We first operationalise user intent using sentence embeddings and k-NN clustering, allowing the contextualisation of user prompts and execution plans. We then evaluate multiple features to quantify tool-name semantics, tool relevance, coherence, and tool frequency in agentic planning. We create a dataset of tool plans with anomalies by building on existing benchmarks and grafting attacks based on the MITRE ATLAS framework. After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts. This shows its viability for detecting tool poisoning in an Agentic AI environment and introduces an architecture that can serve as a foundation for more secure agentic systems.
