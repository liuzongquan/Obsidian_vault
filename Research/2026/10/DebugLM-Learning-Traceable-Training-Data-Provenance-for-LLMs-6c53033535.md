---
title: "DebugLM: Learning Traceable Training Data Provenance for LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.17884"
tags: ["DebugLM", "数据溯源", "行为追溯"]
---

# DebugLM: Learning Traceable Training Data Provenance for LLMs

提出DebugLM为LLM内建数据溯源标签，可把行为追溯到具体训练数据并在测试时定向拒答。

[阅读原文](https://arxiv.org/abs/2603.17884)

## 内容

arXiv:2603.17884v2 Announce Type: replace
Abstract: Large language models (LLMs) are trained through multi-stage pipelines over heterogeneous data sources, yet developers lack a principled way to pinpoint the specific data responsible for an observed behavior. This lack of observability reduces debugging to reactive patching and makes failures prone to recur under distribution shift or subsequent model updates. To address this limitation, we propose DebugLM, a framework that equips LLMs with built-in data provenance, enabling them to explicitly trace the origins of their behaviors to specific training data sources. Specifically, the model learns to associate its responses with unique provenance tags that indicate the responsible dataset, empowering developers to precisely identify where undesirable behaviors are learned. Building on this capability, DebugLM further supports targeted test-time remediation, enabling developers to selectively trigger targeted refusal for specified data sources without retraining or modifying model parameters. Experiments demonstrate that DebugLM provides accurate behavior tracing in multi-stage training pipelines and effective test-time remediation while preserving the general utility of the model.
