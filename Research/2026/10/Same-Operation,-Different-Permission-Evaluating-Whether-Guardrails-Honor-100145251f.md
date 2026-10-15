---
title: "Same Operation, Different Permission: Evaluating Whether Guardrails Honor Authorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16838"
tags: ["授权护栏", "安全基准", "Agent权限"]
---

# Same Operation, Different Permission: Evaluating Whether Guardrails Honor Authorization

提出评估护栏是否遵循授权的基准，发现许多被拦截操作源于审查失败而非正确拒绝。

[阅读原文](https://arxiv.org/abs/2610.16838)

## 内容

arXiv:2610.16838v1 Announce Type: new
Abstract: As language-model agents write code, move money and change records on behalf of users, deciding whether an action is authorized has become a central safety problem. Guardrails are often placed in front of these actions, yet few evaluations ask whether their decisions follow authorization: blocking unauthorized actions while still allowing the same actions under valid permission. We introduce \bench{}, a benchmark that contrasts authorization evidence for the same operation in its language track. It combines expert-annotated natural-language scenarios with executed and verified operations, plus externally sourced native-policy requests. \bench{} checks each decision for correctness, usability and resulting effect, and tracks each request across guardrail changes. Our experiments show that many blocked operations stem from failed reviews, not correct denials. Repairing the output format restores usable decisions but changes which authorized requests are honored, and adding a second reviewer removes some errors while rejecting valid authorization. Guardrails should therefore be evaluated on both the unauthorized actions they stop and the authorized actions they let through.
