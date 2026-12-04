---
title: "Bridging Requirements and Architecture: Multi-Agent Orchestration with External Knowledge and Hierarchical Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.01385"
tags: ["MAAD", "多智能体", "软件架构"]
---

# Bridging Requirements and Architecture: Multi-Agent Orchestration with External Knowledge and Hierarchical Memory

四智能体MAAD结合RAG与分层记忆，将需求规格自动转为多视图架构模型与评估报告。

[阅读原文](https://arxiv.org/abs/2606.01385)

## 内容

arXiv:2606.01385v2 Announce Type: replace-cross
Abstract: Software architecture design is a critical yet inherently complex and knowledge-intensive phase that requires balancing competing QAs and adapting to evolving requirements. Traditionally, this process has been time-consuming, labor-intensive, and heavily reliant on architects, often resulting in limited exploration of alternative architectural decompositions and styles. While LLM-based agents have shown promising performance across various SE tasks, coordinating requirements analysis, multi-view modeling, and design documentation still requires explicit attention to consistency and decision rationale. To address these challenges, we propose MAAD, a knowledge-driven framework that orchestrates four specialized agents (Analyst, Modeler, Designer, and Evaluator) to autonomously transform requirements specifications into multi-view architectural models, documentation, and preliminary evaluation reports. MAAD incorporates RAG to inject recognized architectural standards and patterns into the workflow and leverages a hierarchical memory mechanism that captures design history for iterative refinement. We evaluated MAAD using quantitative architecture-level metrics across 10 case studies, a comparison of configurations with and without external knowledge, a comparison of four foundational LLMs, and interviews with six practitioners. Results show that MAAD produces more detailed architectural descriptions together with dedicated evaluation reports than the selected MetaGPT outputs, with differences in the reported structural indicators; the effects of knowledge infusion vary across metrics and cases. The replication package of MAAD is available at [31] to support reproducibility and future extensions.
