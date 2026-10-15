---
title: "Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18579"
tags: ["System One", "决策失败", "智能体循环"]
---

# Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops

用行为方法诊断System One模型在智能体循环中的决策失败，发现多数错误动作源于读对后组合失败。

[阅读原文](https://arxiv.org/abs/2610.18579)

## 内容

arXiv:2610.18579v1 Announce Type: new
Abstract: System One models choose an agent's next action by scoring a supplied set of options in a single pass. This makes them fast and cheap, but when they choose wrongly there is nothing to inspect: did the model misread what the agent has seen, or read it correctly and still act wrongly? We answer behaviorally. On a frozen benchmark of agent decision states from simulated environments, customer-service policies, tool use, web navigation and coding, we pair every next-action question with factual probes about the same state, each answered independently. Across seventeen fast systems and a reasoning model, the answer is consistent: most wrong actions follow correct reading, and the more accurate a system, the more of its errors take this form. These errors are not noise; they gather on the same states across systems of every kind. Where the probed facts provably determine the action, models that read every fact still fail to combine them, and their own answers, composed by code, repair the failure. On real states, what is missing is often not a fact but the next sub-goal.
