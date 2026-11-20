---
title: "MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25526"
tags: ["MATE", "移动Agent", "运行时防护"]
---

# MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control

提出MATE移动Agent执行层防护系统，MobileSafetyBench高风险拦截率从29.7%升至97.0%。

[阅读原文](https://arxiv.org/abs/2611.25526)

## 内容

arXiv:2611.25526v1 Announce Type: cross
Abstract: Mobile agents on personal smartphones can affect private data, payments, settings, and the foreground screen. We present MATE (Mobile Agent Trustworthy Execution), an execution-layer system that controls the boundary between agent action proposals and device effects without modifying the underlying model. MATE represents each UI primitive as a structured action record that combines the instruction, target app, screen context, primitive, and action fields. Runtime Guardrail (RG) maps this record to an allow, block, or user-approval decision; Predefined Task Routing (PTR) serves recurring requests through verified routes with post-execution screen checks; and a floating interface keeps execution in a compact overlay. On MobileSafetyBench, MATE raises high-risk blocking from 29.7% to 97.0% under GPT-4o. On AndroidWorld, it reduces LLM calls by up to 6x and raises recurring-use task success to 95.7%.
