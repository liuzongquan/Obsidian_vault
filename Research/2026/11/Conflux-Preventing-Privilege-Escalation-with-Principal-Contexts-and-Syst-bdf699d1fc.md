---
title: "Conflux: Preventing Privilege Escalation with Principal Contexts and System-Level Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08768"
tags: ["Conflux", "权限提升", "智能体安全"]
---

# Conflux: Preventing Privilege Escalation with Principal Contexts and System-Level Evaluation

提出基于主体上下文的防御Conflux与内核ITES，证明在完全中介等条件下可阻止权限提升，并给出两个系统级评估器。

[阅读原文](https://arxiv.org/abs/2611.08768)

## 内容

arXiv:2611.08768v1 Announce Type: cross
Abstract: LLM agents combine information from multiple principals while acting externally. We formalise privilege escalation (PE) as the system-level security objective: an action may proceed only if every principal that influenced it would allow it. Model-level defences remain probabilistic, so enforcement must sit outside model judgement. We present Conflux, a principal-context defence. Its kernel, ITES, derives authority from provenance and the organisation's existing access-control system and intersects the permissions of every influencing principal. We prove a conditional authority-confinement theorem: under complete mediation, no-laundering provenance, a known non-empty decision context, fresh permission checks, and action binding, the kernel admits no action that escalates privilege with respect to any recorded influencing principal. The theorem covers the represented value-influence fragment; control influence from tool, branch, recipient, or plan-step selection remains a refinement obligation. Conflux extends the kernel with independent policy ports, argument-aware authorisation, disclosure, consent, delegation, restriction, and exposure planning. We describe two system- level evaluators. SLED is a black-box evaluator: it exhaustively explores a declared finite model of a defence up to a bound. SLED-V is a white-box evaluator: it checks a serialisable intermediate representation against security and provenance properties. The evidence is bounded and partial. The appendix reports retained AgentDojo, SLED, and SLED-V results, including the limits of those runs. No result in this paper is an unbounded deployment guarantee.
