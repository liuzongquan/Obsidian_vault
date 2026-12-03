---
title: "Simulating AI Policy with Multi-Agent LLMs: Dated Policy Data, Stakeholder Impacts, and Coalition Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.03553"
tags: ["PolicyCast", "多智能体", "政策预测"]
---

# Simulating AI Policy with Multi-Agent LLMs: Dated Policy Data, Stakeholder Impacts, and Coalition Dynamics

构建含1260条AI政策的PolicyCast模拟数据集，发现任务专用微调与统一上下文优于多智能体分解。

[阅读原文](https://arxiv.org/abs/2609.03553)

## 内容

arXiv:2609.03553v2 Announce Type: replace
Abstract: Large language model (LLM) agents are increasingly used to simulate governance, diplomacy, and policy debates. Yet these simulations are rarely validated against documented outcomes, leaving open whether convincing dialogue yields accurate policy forecasts or genuine agent coordination. We introduce PolicyCast, a dataset and multi-agent simulation testbed built from 1,260 AI policies and 711 expert analyses, in which language model agents predict policy passage, affected stakeholders, and benefit or harm from evidence dated before each decision, while official legislative records, researched cases, and assessments extracted from expert analyses stay separate. On 12 broad stakeholder categories (644 records, 1,331 impact pairs), LoRA fine-tuning of Qwen2.5-7B achieves 0.62 relevance F1 and 0.85 impact macro-F1, outperforming much larger prompted baselines (Qwen2.5-72B and DeepSeek-V3) by at least 0.18 relevance F1 and 0.17 impact macro-F1 on identical cases and labels. On 34 finer stakeholder roles (153 policies), predicting all actors in one joint prompt outperforms separate actor agents across GPT-3.5, DeepSeek-V3, and Qwen2.5-72B by 0.07 to 0.12 impact macro-F1, and collaborative revision shifts scores by at most 0.02. Multi-round dialogue yields no consistent macro-F1 gain, and in a controlled replay of 121 accepted proposals on DeepSeek-V3 recipients, a partner's full persuasive pitch raises action adoption from 5.8% to 35.5%, whereas merely naming the action as an available option reaches 40.5%. These findings show that task-specific supervision and unified context outperform multi-agent decomposition for policy prediction, while simulated interaction steers actions through option exposure rather than persuasion and requires grounding against institutional records.
