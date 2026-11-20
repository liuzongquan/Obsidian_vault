---
title: "How to \"train\" a surgeon? Benchmarking generalist agents in surgical scene understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11437"
tags: ["SurgKnowBench", "手术场景理解", "MLLM Agent"]
---

# How to "train" a surgeon? Benchmarking generalist agents in surgical scene understanding

提出手术场景理解诊断基准与SurgAgentGym智能体环境，发现细粒度定位与专家评估仍是瓶颈。

[阅读原文](https://arxiv.org/abs/2611.11437)

## 内容

arXiv:2611.11437v2 Announce Type: replace-cross
Abstract: Evaluating general-purpose multimodal large language models (MLLMs) for surgical scene understanding remains limited due to scarce surgical data and fragmented evaluation protocols. We address these challenges through a two-stage evaluation framework for surgical scene understanding. In Stage I, we introduce SurgKnowBench, a diagnostic benchmark that harmonizes public surgical datasets across procedures and tasks and evaluates proprietary and open-source MLLMs to map the boundary of pretrained surgical competence. SurgKnowBench reveals that current models retain partial visual priors but remain weak on relational and procedural understanding and workflow assessment. Building on this failure frontier and motivated by the scaffolded nature of surgical training, we introduce SurgAgentGym, an agentic environment where general-purpose MLLM agents can use bounded knowledge search over SurgWiki and general-purpose visual grounding for surgical tasks. SurgAgentGym evaluates whether generalist agents can improve surgical understanding at inference time through tool-mediated evidence use, without additional surgical training. Our results show that agentic inference narrows the gap mainly for perception-heavy tasks, while fine-grained localization and expert-style assessment remain persistent bottlenecks. This opens a path toward future studies of agentic surgical understanding.
