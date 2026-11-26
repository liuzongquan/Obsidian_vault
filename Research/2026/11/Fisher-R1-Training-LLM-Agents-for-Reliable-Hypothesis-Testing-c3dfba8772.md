---
title: "Fisher-R1: Training LLM Agents for Reliable Hypothesis Testing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07437"
tags: ["Fisher-R1", "P-Bench", "假设检验"]
---

# Fisher-R1: Training LLM Agents for Reliable Hypothesis Testing

构建P-Bench与RL训练的Fisher-R1-14B，假设检验成功率较DeepSeek-V4-Pro提升21%。

[阅读原文](https://arxiv.org/abs/2608.07437)

## 内容

arXiv:2608.07437v2 Announce Type: replace
Abstract: Reliable hypothesis testing is the foundation of many empirical scientific claims. Large language model (LLM) agents are increasingly used to automate this process, as they can inspect datasets, generate code, and produce analyses end-to-end. However, we show that they frequently make subtle inferential errors that lead to incorrect conclusions despite correctly executed analyses. Existing benchmarks fail to capture this failure mode, as they rarely assess whether a reported p-value is statistically valid given the assumptions underlying the data. We address this gap by building P-Bench, a benchmark comprising 425 open-ended, realistic hypothesis-testing tasks spanning economics, biology, and medicine. Each task requires an agent to select a statistical method, compute a p-value, and draw a conclusion given only a scientific hypothesis and a dataset. We further introduce Fisher-R1, an open-weight LLM agent trained for rigorous hypothesis testing using synthetic tasks and reinforcement learning. On P-Bench, Fisher-R1-14B substantially improves over its backbone and outperforms strong proprietary and open-source baselines, including GPT-5.4 and DeepSeekV4-Pro, achieving a 21% average relative improvement in single-trial success over DeepSeek-V4-Pro, with gains up to 26% on the most challenging tasks. Our results demonstrate that current LLM agents lack reliable statistical reasoning for hypothesis testing and that reinforcement learning on tasks with verified statistical reward substantially improves reliability.
