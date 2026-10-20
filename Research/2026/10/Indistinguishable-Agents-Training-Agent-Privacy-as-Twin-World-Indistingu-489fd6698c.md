---
title: "Indistinguishable Agents: Training Agent Privacy as Twin-World Indistinguishability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25161"
tags: ["智能体隐私", "孪生世界", "GRPO"]
---

# Indistinguishable Agents: Training Agent Privacy as Twin-World Indistinguishability

提出孪生世界不可区分性训练智能体隐私，购物与消息任务中消除披露判定漏掉的泄漏。

[阅读原文](https://arxiv.org/abs/2610.25161)

## 内容

arXiv:2610.25161v1 Announce Type: cross
Abstract: LLM agents search, shop and send messages for their users, and every action is seen by some party. Existing privacy training rewards agents for not mentioning protected items, yet an observer can infer a private fact from what the agent does. Since an observer learns a fact only if its view changes with the fact, we propose \methodfull (\method), which trains on twin worlds that differ only in the private fact. A frozen distinguisher scores each observer's view by its log-likelihood ratio for the true world, and paired GRPO trains the agent on task success minus this ratio. We prove that this objective controls the Bayes success of every observer on every channel. On shopping and messaging tasks \method removes the leakage that disclosure judges and query-level rewards miss, while the agent still completes its tasks.
