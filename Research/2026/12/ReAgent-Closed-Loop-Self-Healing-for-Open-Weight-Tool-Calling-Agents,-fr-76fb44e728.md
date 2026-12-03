---
title: "ReAgent: Closed-Loop Self-Healing for Open-Weight Tool-Calling Agents, from Structural Hallucinations to Decision Errors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02795"
tags: ["ReAgent", "工具调用Agent", "自愈闭环"]
---

# ReAgent: Closed-Loop Self-Healing for Open-Weight Tool-Calling Agents, from Structural Hallucinations to Decision Errors

提出ReAgent闭环自愈流程，任务成功率由14.5%升至60%，接近GPT-4.1且成本不足三分之一。

[阅读原文](https://arxiv.org/abs/2612.02795)

## 内容

arXiv:2612.02795v1 Announce Type: cross
Abstract: When language-model agents can modify databases, hallucinations manifest as erroneous actions. Untuned, Aya Expanse 32B solves 14.5% of {\tau} 2-bench's customer-service test tasks, and 95% of its conversations invoke an unavailable tool, fabricate an argument or repeat a failed call. We present ReAgent, a closed loop in which a rule-based classifier localises failures, an open-weight teacher supplies corrections verified by the benchmark, QLoRA retrains the student, and a pre-registered gate decides whether the updated adapter is deployed. On held-out tasks, hallucinated conversations fall from 95% to 10% and task success rises to 51.5%; run autonomously, the gate rejects an adapter that hallucinates less but solves no additional tasks. The residual failures are decision errors, which neither our detectors nor reinforcement learning corrected. Extending training on the same verified data did: task success reached 60.0% (+9.9 points, 95% CI +3.9 to +16.0), comparable to GPT-4.1 (61.5%) at under a third of its cost per conversation, while state changes made without the customer's consent fell from 0.152 to 0.010 per conversation and general capability was preserved. Code, data and adapters are linked above.
