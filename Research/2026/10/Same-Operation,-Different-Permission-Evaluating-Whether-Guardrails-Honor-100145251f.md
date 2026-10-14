---
title: "Same Operation, Different Permission: Evaluating Whether Guardrails Honor Authorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16838"
tags: ["授权护栏", "同一操作", "权限基准"]
---

# Same Operation, Different Permission: Evaluating Whether Guardrails Honor Authorization

提出授权护栏基准，对比同一操作在不同授权证据下的放行与阻止决策。

[阅读原文](https://arxiv.org/abs/2610.16838)

## 内容

arXiv:2610.16838v1 Announce Type: new
Abstract: As language-model agents write code, move money and change records on behalf of users, deciding whether an action is authorized has become a central safety problem. Guardrails are often placed in front of these actions, yet few evaluations ask whether their decisions follow authorization: blocking unauthorized actions while still allowing the same actions under valid permission. We introduce \bench{}, a benchmark that contrasts authorization evidence for the same operation in its language track. It combines expert-annotated natural-language scenarios with executed and verified operations, plus externally sourced native-policy requests. \bench{} checks each decision for correctness, usability and resulting effect, and tracks each request across guardrail changes. Our experiments show that many blocked operations stem from failed reviews, not correct denials. Repairing the output format restores usable decisions but changes which authorized requests are honored, and adding a second reviewer removes some errors while rejecting valid authorization. Guardrails should therefore be evaluated on both the unauthorized actions they stop and the authorized actions they let through.
