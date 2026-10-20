---
title: "Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.14590"
tags: ["LLM智能体安全", "形式化验证", "系统综述"]
---

# Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement

PRISMA系统综述38项研究，梳理LLM智能体的规约、验证与执行，指出规约是瓶颈且无方法同时满足可靠性、完备性与可用性。

[阅读原文](https://arxiv.org/abs/2608.14590)

## 内容

arXiv:2608.14590v2 Announce Type: replace
Abstract: Large Language Model (LLM) agents take irreversible real-world actions, yet no system gives formally grounded, task-level safety guarantees for their plans. We examined this gap in a PRISMA 2020 systematic review of six databases (20-29 May 2026) covering LLM agent specification, verification, and enforcement (2022-2026). We narratively synthesized 38 studies, assessed risk of bias per study, and graded evidence certainty with GRADE. First, specification is the bottleneck: natural-language-to-formal translation reaches only 24.8-34.2% semantic correctness on one Planning Domain Definition Language (PDDL) benchmark. Second, runtime monitoring is the most mature enforcement strategy, reducing unsafe actions by 65.37% in one household-agent study, without complete guarantees. Third, in one $\tau$-Bench study of transactional tool-use agents, blocking 94% of unsafe actions left safe task completion below 5%, as agents found unsafe alternatives (the verifier tax). Fourth, no approach simultaneously achieves soundness, completeness, scalability, semantic grounding, and utility preservation. We contribute a three-level taxonomy and a ten-problem research agenda.
