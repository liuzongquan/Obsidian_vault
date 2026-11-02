---
title: "PrivacyFlow: Privacy in AI Agents through Information Flow Analysis and Consequence-Aware Risk Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40714"
tags: ["智能体隐私", "上下文完整性", "PrivacyBench"]
---

# PrivacyFlow: Privacy in AI Agents through Information Flow Analysis and Consequence-Aware Risk Management

发布agentic PrivacyBench（5873任务）与PrivacyFlow双层防御，六模型下无隐私违规完成序列占比提升22至55个百分点。

[阅读原文](https://arxiv.org/abs/2610.40714)

## 内容

arXiv:2610.40714v1 Announce Type: cross
Abstract: Autonomous LLM agents executing multi-step workflows over personal data often misalign with user privacy expectations and leak sensitive, out-of-context information. Although Contextual Integrity (CI) formalizes this problem, existing benchmarks and defenses rarely operationalize CI for realistic multi-step task sequences in evolving environments. In this work, we first introduce agentic PrivacyBench, a benchmark of 5873 tasks in 986 task sequences with dynamic environment updates and CI-grounded allow-sets for sensitive information. We also introduce PrivacyFlow, a defense that separates deliberative privacy planning (System 2) from task execution (System 1), treating each sharing decision as a structured risk-management problem. Before execution, PrivacyFlow traces the provenance and purpose of each planned data flow, models recipient background knowledge, and simulates what external actors could infer. This allows us to model the downstream consequences of disclosure, including inference attacks and context-dependent harms. It then weighs the remaining disclosure risk against task utility and executes a minimized plan, blocks it, or consults the user. Across six models, PrivacyFlow significantly reduces step-level privacy failures and raises the share of completed task sequences without a detected privacy violation by 22--55 percentage points. We further highlight a new privacy--utility--autonomy tradeoff: allowing PrivacyFlow to proactively prompt the user in case of uncertainty can increase authorized task completion at the cost of shifting decision effort back to the user. Our results suggest that proactive CI reasoning can substantially improve agentic privacy and motivate further study of this tradeoff.
