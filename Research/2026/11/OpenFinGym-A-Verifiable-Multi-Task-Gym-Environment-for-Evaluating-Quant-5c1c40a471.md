---
title: "OpenFinGym: A Verifiable Multi-Task Gym Environment for Evaluating Quant Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.26350"
tags: ["OpenFinGym", "量化智能体", "评测环境"]
---

# OpenFinGym: A Verifiable Multi-Task Gym Environment for Evaluating Quant Agents

发布统一量化金融智能体训练与评测环境OpenFinGym，覆盖预测、市场生成、实时交易与欺诈检测，支持自动任务构建与防泄漏运行时。

[阅读原文](https://arxiv.org/abs/2606.26350)

## 内容

arXiv:2606.26350v3 Announce Type: replace
Abstract: Although large language model agents are increasingly applied to quantitative-finance workflows, their evaluation remains fragmented across isolated tasks, while the financial relevance of benchmark tasks is often overlooked. Yet financial workflows are inherently multi-stage, spanning interdependent tasks such as forecasting, strategy construction, risk management, and trading. Existing platforms typically focus on a single task, and can therefore overstate agent competence and fail to reveal weaknesses in generalization, real-market interaction, and financially meaningful decision-making. We introduce OpenFinGym, a unified gym environment for quantitative-finance agent development that covers forecasting, market generation, real-time trading, and fraud detection under a single execution and verification interface. OpenFinGym additionally provides an automated task-construction pipeline that turns quantitative finance publications into executable task packages; a containerised runtime with a host-side verifier service that supports scalable agent rollouts and prevents runtime train-test leakage; a paper trading engine with a low-latency data-stream design; deferred-resolution support for long-horizon and event-market forecasts; and integration for SFT and RL post-training.
