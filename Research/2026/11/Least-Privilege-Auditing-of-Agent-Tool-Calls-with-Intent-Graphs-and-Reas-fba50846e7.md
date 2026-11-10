---
title: "Least-Privilege Auditing of Agent Tool Calls with Intent Graphs and Reasoning-Guided Escalation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11305"
tags: ["意图图", "工具调用审计", "提示注入"]
---

# Least-Privilege Auditing of Agent Tool Calls with Intent Graphs and Reasoning-Guided Escalation

用意图图对智能体工具调用做最小权限运行时审计，确定性循环检查耗时中位5.7微秒，可疑调用升级至推理守护模型。

[阅读原文](https://arxiv.org/abs/2611.11305)

## 内容

arXiv:2611.11305v1 Announce Type: cross
Abstract: LLM agents that call tools are exposed to indirect prompt injection: instructions hidden in tool outputs can steer an agent into calls the user never asked for. We present a runtime audit that derives an executable intent graph from the user's objective and the deployment's tool catalog with one LLM call per task, and checks every tool call against it with a deterministic loop that makes no LLM call (median 5.7 microseconds per call). Two further mechanisms recover utility. Lookups of the user's own state bypass the audit, because the harm of an attack lies in its write or outward step. The calls that remain flagged are escalated to a reasoning guardian, in the spirit of tool-integrated reasoning models such as START: a reasoning model that sees only the objective, the plan, the call history without tool outputs, and the flagged call, and can verify facts with a restricted Python-expression tool. A current agent showed no baseline attack success, so end-to-end validation remains open.
