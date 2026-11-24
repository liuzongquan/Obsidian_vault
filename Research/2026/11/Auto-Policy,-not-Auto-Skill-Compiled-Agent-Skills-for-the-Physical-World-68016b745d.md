---
title: "Auto-Policy, not Auto-Skill: Compiled Agent Skills for the Physical World"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25091"
tags: ["Edge Skillguard", "调用权限", "Agent安全"]
---

# Auto-Policy, not Auto-Skill: Compiled Agent Skills for the Physical World

揭示Agent技能“借用授权”失效，提出Edge Skillguard以类型化调用策略在消息边界确定性执行，682次生成违规全部拦截。

[阅读原文](https://arxiv.org/abs/2608.25091)

## 内容

arXiv:2608.25091v2 Announce Type: replace
Abstract: Self-evolving Skill harnesses automatically rewrite an agent's procedural knowledge to improve efficiency, yet leave execution authority unconstrained. A Skill specifies how an agent should act, whereas a policy decides which requests may become physical actions; current Skill formats package procedure as markdown and scripts and leave authorization to the model. This gap is critical when a wrong invocation unlocks a door. We term the resulting failure Borrowed Authority: an inter-agent message pairs an instruction with an unverifiable permission claim, and the receiving Skill has no typed way to reject it. Across six open-weight receiver configurations (9,510 episodes), models execute 87% of unauthorized requests with no rule, 91% under a one-line rule, 25% when given the full policy in prose and a state-reading tool, and 18% behind a dedicated LLM checker. Failures concentrate on near misses (case variants, whitespace, wildcards, or just-expired readings), and where bare commands hesitate, an unverified claim displaces state checks. We propose Edge Skillguard, a typed invocation policy co-versioned with the actuator-owning Skill and enforced at the message boundary by a deterministic, fail-closed evaluator over leases, world state, and sensor freshness. Rather than using models as runtime filters, Edge Skillguard compiles prose rules offline behind an admission and operator-lattice tightening gate: across all six configurations and five policies, gated compilation yields verified guards (28/30 zero-shot, 30/30 after one feedback turn) and blocks 12/12 model-generated loosenings. On an edge testbed, Edge Skillguard admits 0/682 generated violations and 150/150 authorized requests at about 1 ms per decision, keeping invocation policy a fixed point outside the evolving harness's reach. Code and data: https://github.com/zhonghaozhan/edge-skillguard
