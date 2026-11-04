---
title: "When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04182"
tags: ["SLA", "完成判定", "服务状态"]
---

# When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements

提出以独立控制面观测服务状态谓词来判定Agent任务完成，实验显示代理自评完成常与后续观测不一致。

[阅读原文](https://arxiv.org/abs/2611.04182)

## 内容

arXiv:2611.04182v1 Announce Type: cross
Abstract: Large language model (LLM) agents increasingly act as service consumers. They select operations and report whether a task is complete. In an asynchronous distributed service, an accepted call or immediate state read does not establish that the required state became observable by its deadline. We introduce execution-grounded completion contracts, which treat completion as a service-level outcome. An independent control plane observes a deadline-bound service-state predicate, admits completion, and directs recovery while the agent performs the task. We evaluate placement and deletion in a live multi-provider data service with heterogeneous models and an injected transfer delay. Across policies, some tasks that missed the deadline were accepted and some that met it were rejected. Under enforcement, accepted completions remained consistent with later observations; all included healthy tasks completed, and unresolved faulted tasks terminated as unverified. The results show that completion of these tasks can be governed by independent observation of service state rather than by the agent's self-assessment.
