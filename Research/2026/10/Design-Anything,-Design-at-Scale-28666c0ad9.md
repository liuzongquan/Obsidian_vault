---
title: "Design Anything, Design at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24771"
tags: ["Design Anything", "意图执行图", "设计Agent"]
---

# Design Anything, Design at Scale

提出图结构设计编排器Design Anything，以意图-执行图保住设计约束，在19个设计域228任务上约束满足率超同模型基线约15%。

[阅读原文](https://arxiv.org/abs/2610.24771)

## 内容

arXiv:2610.24771v1 Announce Type: new
Abstract: As multimodal resources are transformed into media outputs, agentic AI is expected to stay aligned with design intent over long horizons. Designers follow briefs specifying goals, constraints, and deliverables, with later work building on earlier decisions. Recent work reuses design experience across tasks, yet alignment among artifacts within one project remains challenging. Agents therefore need to preserve and apply this intent across domains and as projects grow. We introduce Design Anything, a graph-based harness that preserves design intent outside the model and binds deliverables to the workflow steps that produce them through an intent-execution graph. A task contract retains constraints and decisions, selected designs become explicit inputs to later generations, and a deterministic controller uses bindings and execution records to check output types and counts, identify outstanding deliverables, and guide subsequent turns. We also introduce DesignAnything-Bench, with 228 tasks across 19 design domains, including 38 project families at scales of 6, 14, and 24 artifacts. With the LLM held fixed, Design Anything satisfies 85.0% and 92.5% of the brief's factual constraints with DeepSeek V4.1 Flash High and GPT-5.6 Sol High, respectively, exceeding the strongest same-model baselines by 15.4% and 14.4%. These gains reach 25.1% and 23.0% on 24-artifact tasks. Under each model, Design Anything leads or ties in constraint satisfaction in 18 of 19 domains. Professional designers also prefer its complete deliverable sets over those of same-model baselines in a blind evaluation.
