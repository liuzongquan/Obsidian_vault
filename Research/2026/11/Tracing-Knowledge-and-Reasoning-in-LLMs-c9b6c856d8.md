---
title: "Tracing Knowledge and Reasoning in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.17461"
tags: ["知识追踪", "推理追踪", "基准分析"]
---

# Tracing Knowledge and Reasoning in LLMs

提出以任务为中心的模型内部处理刻画框架，在16个LLM与24个基准上区分检索主导与推理主导任务。

[阅读原文](https://arxiv.org/abs/2611.17461)

## 内容

arXiv:2611.17461v2 Announce Type: replace
Abstract: Current evaluations of Large Language Models (LLMs) report performance at the dataset or task level, revealing what a model achieves but offering little insight into the internal processing associated with its performance. We propose a task-centric framework for characterising the model-internal processing elicited by a benchmark. It combines attention- and activation-based signals with representation-based measures to characterise benchmarks spanning a continuum from retrieval-dominant to reasoning-dominant and to surface failure modes that task-level scores conceal. We evaluate 16 LLMs across 24 diverse benchmarks and conduct targeted internal-state analyses on representative models and tasks, observing systematic differences in processing between knowledge-centric and reasoning-centric tasks. We shift evaluation from asking what score a model achieves toward characterising the processing patterns associated with that score, potentially supporting more targeted benchmark selection and more informed model choice. We open source our code at https://github.com/extraordinarylab/trace-kr.
