---
title: "BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04538"
tags: ["BankGateBench", "人工升级", "银行Agent"]
---

# BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents

BankGateBench用83组扰动场景评测银行智能体何时需转人工，最佳模型解出46.6%场景组。

[阅读原文](https://arxiv.org/abs/2612.04538)

## 内容

arXiv:2612.04538v1 Announce Type: new
Abstract: LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole tasks, focus on adversarial requests, or rely on labels from LLM annotators. They do not directly measure whether an agent identifies when an individual banking action requires human review. We introduce a pipeline that translates regulatory and policy clauses into executable rules and use it to build BankGateBench, a benchmark of 558 synthetic scenarios organized into 83 perturbation sets. The benchmark includes 65 applicable rules drawn from U.S. regulations, card-network and investor requirements, and bank policies, plus 39 non-applicable EU and UK rules as distractors. We evaluate three language models using each bank's rulebook, counting a set as solved only when every scenario in it is labeled correctly. Averaged across three runs, the best model solves 46.6% of sets. The strongest models make different errors: one misses 26.7% of actions requiring approval, while another escalates 25.5% of actions that may proceed. These results show that models perform less consistently across related cases than on individual scenarios.
