---
title: "Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19237"
tags: ["LLM Agent", "授权审计", "人机审批"]
---

# Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers

形式化拒绝安全与有界授权完整性，审计模型、执行框架和工作流三层的人机审批失效。

[阅读原文](https://arxiv.org/abs/2611.19237)

## 内容

arXiv:2611.19237v1 Announce Type: new
Abstract: Human approval provides effective control only if rejected work stops and authorized work completes. We formalize refusal safety and bounded authorization completeness, and audit three execution boundaries: the model selects a call, the harness schedules and resumes it, and the workflow routes the decision to a protected effect. Paired decisions, exact traces, and native business-state witnesses support experiments with three models, five prompt arms, four runtime approval designs, two additional framework replays, and 100 public workflow sources.
The paired model panel leaves seven of 300 approvals unfinished despite zero denied effects; parallel confirmation loses an approved branch in three tasks per model, restoration omits 336/672 CrewAI approvals, and four of 59 comparable n8n workflows execute after Reject. Comparing intent, generated calls, dispatch, and native effects identifies the first observable divergence and its repair target. This yields a practical audit contract that makes both refusal safety and authorization completeness independently verifiable, converting human approval from a procedural formality into an enforceable control boundary between intent and real-world effect.
