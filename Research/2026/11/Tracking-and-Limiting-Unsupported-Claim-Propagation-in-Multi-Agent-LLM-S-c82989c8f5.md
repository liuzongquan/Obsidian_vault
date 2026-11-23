---
title: "Tracking and Limiting Unsupported Claim Propagation in Multi-Agent LLM Systems: A Provenance-Aware Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26957"
tags: ["无据主张传播", "溯源框架", "多智能体流水线"]
---

# Tracking and Limiting Unsupported Claim Propagation in Multi-Agent LLM Systems: A Provenance-Aware Framework

研究多智能体流水线中无据主张的语义漂移，比较保留溯源信息的框架与基线在同构/异构管线下的差异。

[阅读原文](https://arxiv.org/abs/2611.26957)

## 内容

arXiv:2611.26957v1 Announce Type: cross
Abstract: This research examines how unsupported claims change as they move through multi-agent pipelines. It also examines whether preserving provenance can reduce these changes. We test both homogeneous and heterogeneous pipelines. Homogeneous pipelines use the same model across agents, while heterogeneous pipelines use different models. We compare the baseline with a provenance-aware framework. The framework passes each claim with its support status, source, evidence and transmission history. No new evidence is introduced during transmission. We measure changes in claim meaning, unsupported detail accretion, semantic drift, and provenance preservation. These metrics show whether the framework limits unsupported changes as claims pass between agents.
