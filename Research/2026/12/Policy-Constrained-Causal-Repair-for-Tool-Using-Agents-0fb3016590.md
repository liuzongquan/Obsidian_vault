---
title: "Policy-Constrained Causal Repair for Tool-Using Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00565"
tags: ["工具调用Agent", "因果修复", "策略约束"]
---

# Policy-Constrained Causal Repair for Tool-Using Agents

提出策略约束因果修复护栏评估多步恢复计划，600组电信场景安全完成率由72.8%升至80.7%。

[阅读原文](https://arxiv.org/abs/2612.00565)

## 内容

arXiv:2612.00565v1 Announce Type: new
Abstract: A tool call can follow every policy rule and still cause harm. After a payment times out, an authorized retry can charge the customer twice. We introduce Policy-Constrained Causal Repair, a guardrail that evaluates multi-step recovery plans rather than isolated calls. It discards any plan that can violate policy on any branch, uses randomized logs to bound all candidate risks simultaneously so guarantees survive selection, and enforces the closest certified plan across subsequent turns. Across exact environments, our certificates achieve a 0% false-certification rate, while plan enforcement prevents the $3.7\times$-$7\times$ risk violations of single-call approvals. On 600 paired held-out telecom episodes with ambiguous timeouts across five agents, our certified plans eliminate all 56 duplicate-write harms of the nearest compliant repair and raise safe completion from 72.8% to 80.7%.
