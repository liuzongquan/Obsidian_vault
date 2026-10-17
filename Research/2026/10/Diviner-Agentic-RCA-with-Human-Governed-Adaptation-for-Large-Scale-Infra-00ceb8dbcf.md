---
title: "Diviner: Agentic RCA with Human-Governed Adaptation for Large-Scale Infrastructure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21281"
tags: ["Diviner", "根因分析", "Meta"]
---

# Diviner: Agentic RCA with Human-Governed Adaptation for Large-Scale Infrastructure

论文介绍 Meta 的 Agent 化根因分析系统 Diviner，以编码-执行-评估-适应四阶段生命周期组织可审计的故障定位。

[阅读原文](https://arxiv.org/abs/2610.21281)

## 内容

arXiv:2610.21281v1 Announce Type: new
Abstract: Root-cause analysis (RCA) in large-scale distributed systems is challenging because a single symptom can cross service, data, configuration, compute, and organizational boundaries. Responders must assemble incomplete evidence and coordinate experts who hold different parts of the causal path. Generic language-model agents do not solve this problem through tool access alone: they can use stale or mistimed context, interpret failed queries as absent symptoms, report unsupported system state, and overload observability services designed for human-paced use.
We present Diviner (Domain-Informed Verifiable Incident Navigation through Evidence and Review), an agentic RCA system operating at Meta and organized around a four-stage reliability lifecycle. Encode combines a large corpus of reviewed incidents with service-owner expertise to produce scoped, versioned skills, workflows, typed tools, and an incident knowledge graph. Execute uses an adaptive Lead and context-isolated workers to apply relevant knowledge to point-in-time evidence and maintain evidence-linked hypotheses. Evaluate compares saved investigation trajectories with responder-reviewed outcomes to measure exact cause, useful direction, and Groundedness. Adapt uses recurring gaps and on-call feedback to derive focused operational- knowledge updates, admitting them only after replay, quality checks, and owner approval.
