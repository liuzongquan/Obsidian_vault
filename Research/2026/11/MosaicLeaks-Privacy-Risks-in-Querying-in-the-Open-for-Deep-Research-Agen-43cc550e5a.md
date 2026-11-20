---
title: "MosaicLeaks: Privacy Risks in Querying-in-the-Open for Deep Research Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30727"
tags: ["MosaicLeaks", "深度研究Agent", "隐私泄露"]
---

# MosaicLeaks: Privacy Risks in Querying-in-the-Open for Deep Research Agents

构建1001个多跳深度研究任务的隐私基准，并提出PA-DR强化学习方案将泄露率从34.0%降至6.5%。

[阅读原文](https://arxiv.org/abs/2605.30727)

## 内容

arXiv:2605.30727v2 Announce Type: replace
Abstract: Deep research agents increasingly combine private local documents with external tools like web retrieval, creating a privacy risk: an agent's external queries may leak sensitive information from its local context. This risk is amplified by the mosaic effect, where individual queries may appear harmless but become revealing in aggregate. We introduce MosaicLeaks, a benchmark of 1,001 multi-hop deep research tasks that chain private enterprise documents and a public web corpus, forcing agents to make external queries that depend on local information. We evaluate leakage with an adversary LLM that observes only the agent's external queries and attempts to infer private information at three levels: the agent's research intent, answers to specific private questions and verifiable claims about the enterprise documents. We find that models across families and sizes frequently leak at all three levels, that zero-shot privacy prompting has inconsistent effects across models and that reinforcement learning for task performance alone worsens leakage. To address this, we propose Privacy-Aware Deep Research (PA-DR), an RL framework that combines situational rewards for task success with a learned privacy classifier to provide dense credit assignment over both per-query and mosaic-level leakage. Training Qwen3-4B-Instruct with PA-DR improves accuracy from 48.7% to 58.1% and reduces Privacy Leakage from 34.0% to 6.5%.
