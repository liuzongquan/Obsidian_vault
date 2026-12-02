---
title: "Dependency-Complete Tool Discovery for Enterprise AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01375"
tags: ["工具发现", "依赖完整", "企业智能体"]
---

# Dependency-Complete Tool Discovery for Enterprise AI Agents

研究企业智能体工具发现中依赖缺失问题，提出版本条件化可执行支持与依赖引导发现，缓存降低索引输入35.93%。

[阅读原文](https://arxiv.org/abs/2612.01375)

## 内容

arXiv:2612.01375v1 Announce Type: new
Abstract: Tool retrieval can identify a relevant operation while omitting the prerequisites or completion evidence required to finish a task. We formulate version-conditioned executable support and implement dependency-guided discovery with source-bound index reuse. A finite study covers 72 contexts, six methods, and two exposure budgets, yielding 864 old/new records. A separate source-derived study executes public ticket, trading, retail, and airline tool bodies with Qwen3-32B and Llama-3.1-70B-Instruct: 24 held-out roots, seven canonical methods, 336 lifecycles, and 1,008 assigned model calls. Full rediscovery and simple caching with incremental completion expose support for every feasible revised root. Their revised goal completions are 19/24 versus 18/24 for Qwen and 6/24 for both under Llama. Caching reduces logical indexing input by 35.93%, while actual planner input tokens are nearly equal or higher. A 256-lifecycle CPU supplement exercises mixed-scope catalogs above the 24-tool exposure cap and retains equal feasible-task completion across the two methods. Independent replay checks source-bound exposure, native state transitions, finite infeasibility, and lifecycle cost. The results distinguish capability discovery from successful model execution and identify the separate costs of current-candidate reuse and finite support certification.
