---
title: "Pollard: Governed Semantic Execution Trees for Framework-Independent AI Agent Control and Replay"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16145"
tags: ["Pollard", "语义执行树", "Agent控制"]
---

# Pollard: Governed Semantic Execution Trees for Framework-Independent AI Agent Control and Replay

提出框架无关运行时Pollard，用受治理语义执行树统一Agent执行、治理与可验证回放。

[阅读原文](https://arxiv.org/abs/2610.16145)

## 内容

arXiv:2610.16145v1 Announce Type: new
Abstract: Agent frameworks can persist checkpoints, trace tool calls, and limit resource use, but these facilities often assign different identities to execution, governance, and replay. We present Pollard, a framework-independent runtime based on governed semantic execution trees. A step identity commits to canonical input, kind, attempt, and parent identity; the same tree records completion, refusal, resource settlement, and branch history. Strict replay returns a verified stored result without invoking the wrapped operation, while a transactional store coordinates reservations across concurrent workers. Under a signed deterministic freeze, two state-model replicas each executed the evaluation transitions without an invariant violation, retained-lease PostgreSQL groups were tested against exact limits, strict replay avoided external calls, and all semantic mutations were detected with no false alarms on the controls. A multi-pair framework matrix preserved reference behavior and verified the trees. A separate cost-capped hosted study exercised live provider paths, and every completed Pollard trial produced a verified tree. Together, the studies support the core mechanisms under explicit lease, boundary, and seal-custody assumptions.
