---
title: "When Local Guarantees Do Not Compose: Orchestrating Agentic Workflows under Shared Resource Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39149"
tags: ["Agent编排", "共享资源约束", "预算认证"]
---

# When Local Guarantees Do Not Compose: Orchestrating Agentic Workflows under Shared Resource Constraints

研究组件级保证在共享预算下不可组合的问题，提出带松弛门与方案认证的编排器。

[阅读原文](https://arxiv.org/abs/2611.39149)

## 内容

arXiv:2611.39149v1 Announce Type: new
Abstract: Agentic systems answer a request by composing separately built components, and a guarantee that holds for each component need not hold for their composition when the components draw on a shared, uncertain resource. We study this problem in travel planning, where an itinerary planner, a budget planner and a packing system are each sound alone but together spend one budget. On 2,728 requests over 88 trips, running them in sequence breaks a shared limit for 20.7% of the budgeted requests that have a feasible plan. Frontier language models orchestrating the same capabilities exceed the money limit in 15-30% of cases, even with a verifier that rechecks plans on the agent's own cost scenarios; certifying their plans on fresh scenarios removes these overruns but leaves a valid plan for only 32-41% of the requests that have one. We report on an orchestrator that composes the three capabilities unchanged. A slack gate estimates from one joint cost model whether a shared resource is at risk, only the components that draw on such a resource are solved jointly, and every released plan is certified on cost scenarios independent of the gate's sample. The orchestrator releases no plan that an independent re-simulation rejects, returns a plan wherever an exhaustive search over the same components finds one (mean utility gap 0.0067), and needs about half as many component calls as always solving jointly. Building it taught us four lessons: the margin on a shared resource must be computed on the joint total; a plan selected on a sample appears safer on that sample than it is, so that 22% of releases fail without certification; certification corrects sampling error but not model error; and the check that decides whether to coordinate must itself be cheap.
