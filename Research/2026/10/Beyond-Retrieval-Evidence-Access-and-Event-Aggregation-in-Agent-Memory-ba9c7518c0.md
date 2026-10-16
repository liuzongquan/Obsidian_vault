---
title: "Beyond Retrieval: Evidence Access and Event Aggregation in Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19474"
tags: ["事件聚合", "Agent记忆", "TallyMem"]
---

# Beyond Retrieval: Evidence Access and Event Aggregation in Agent Memory

结合来源保留证据访问与可执行事件聚合，在 MINTEval 上把 Qwen3-32B 精确匹配从 35.2% 提升到 49.0%。

[阅读原文](https://arxiv.org/abs/2610.19474)

## 内容

arXiv:2610.19474v1 Announce Type: new
Abstract: Questions about an agent's history often require aggregating events, which retrieval alone does not resolve. We combine source-preserving evidence access with executable aggregation. Trajectory Memory (TM) retains the original trajectory and constructs a source-addressable reading view at question time. TallyMem augments it with a reusable event ledger, model-generated event specifications and deterministic execution. With a commit-specific adaptation on 776 questions from 99 held-out MINTEval repositories, TallyMem raises Qwen3-32B exact match from 35.2% to 49.0%, a 13.8-point gain over TM; gains span 12.8-13.9 points across three readers. A controlled probe with event sets parsed independently from raw logs shows an 11.0-point gain, from 82.8% to 93.8%, without routing. On full AMA-Bench, the routed system yields a smaller 1.3-point gain, from 69.8% to 71.1%. These results support executable aggregation on tasks that require combining events, with benefits dependent on the task and event specification, the largest residual system-error category in our diagnostic analysis.
