---
title: "AgentPolicyForge: From Executable Environments to Policy Benchmarks and Adaptive Guards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28989"
tags: ["PolicyGym", "策略守卫", "智能体安全"]
---

# AgentPolicyForge: From Executable Environments to Policy Benchmarks and Adaptive Guards

提出AgentPolicyForge，从可执行环境构建策略基准并迭代训练智能体策略守卫。

[阅读原文](https://arxiv.org/abs/2610.28989)

## 内容

arXiv:2610.28989v1 Announce Type: new
Abstract: Customized agent deployments define policies over tools, resources, and execution conditions. Providing these policies in the task agent's prompt does not reliably prevent violations. Training a guard requires examples of tool calls that comply with or violate those policies. We introduce AgentPolicyForge, a framework that uses executable environments to construct policy benchmarks and iteratively train policy guards. With this framework, we construct PolicyGym, a dataset across ten policy families using 698 scenarios for training data generation and 254 separate held-out scenarios for human-reviewed test sets. Tool calls are executed and their outcomes recorded to help determine whether they comply with the policy. Every violating case uses a permitted tool, requiring checks of arguments, resources, and context rather than tool identity alone. The case construction process supports iterative guard training: an attacker generates requests using retrieved strategies, and the guard is fine-tuned on balanced, environment-verified examples. Training improves policy enforcement even with a fixed archive. Updating the archive further reduces in-domain attack success compared with keeping it fixed. We compare policy-aware task agent self-regulation with a trained policy guard. On PolicyGym, the final guard-based configuration achieves a 40-44% relative reduction in attack success rate and fewer benign rejections than policy prompting alone.
