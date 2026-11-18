---
title: "When Agent Skills Go Stale: Runtime Behavior and Selective Maintenance in Evolving Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22525"
tags: ["Agent技能", "选择性维护", "环境漂移"]
---

# When Agent Skills Go Stale: Runtime Behavior and Selective Maintenance in Evolving Environments

研究环境变化后Agent技能失效问题，提出选择性维护机制，任务准确率最高提升67pp、执行步数减少37%。

[阅读原文](https://arxiv.org/abs/2611.22525)

## 内容

arXiv:2611.22525v1 Announce Type: new
Abstract: Agent skills use past experience and current observations to guide decisions and actions on related tasks. This experience is retained in skill state, whose reuse can amortize inference-time reasoning and environment interaction. When environment changes, parts of this state can become outdated while others remain useful. Across four task settings and two models, we compare skill reuse before and after environment changes. Previously beneficial skills can reduce task performance by over 10 percentage points or increase execution cost by nearly 40% relative to no skill. Task success can also remain unchanged while execution savings decline. These effects depend on which environment-specific details become outdated and the agent's ability to compensate using current observations. We introduce selective maintenance, which replays checks from successful executions without additional model calls. It verifies whether observed differences conflict with skill state, repairs affected content, and validates updates, rebuilding when local repair is insufficient. No description of the change is supplied. Relative to reusing stale state, maintenance improves task accuracy by up to 67pp and reduces execution steps by up to 37%. These results suggest that preserving a skill's inference time value as environments evolve requires selectively maintaining its state.
