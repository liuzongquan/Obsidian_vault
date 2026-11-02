---
title: "Physics-Audited Agentic Discovery in Scientific Machine Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.07379"
tags: ["PA-SciML", "物理审计", "智能体发现"]
---

# Physics-Audited Agentic Discovery in Scientific Machine Learning

PA-SciML将LLM智能体与物理审计结合，在搜索前固定叠加、边界和因果等契约，发现仅按误差选出的代理模型违反物理要求。

[阅读原文](https://arxiv.org/abs/2607.07379)

## 内容

arXiv:2607.07379v2 Announce Type: replace
Abstract: Agentic discovery can yield mechanics surrogates with low validation error that nonetheless violate physical requirements. We present Physics-Audited Agentic SciML (PA-SciML), a framework combining large language model agents with physics auditing. Physical requirements, encoded as contracts such as superposition, boundary conditions, and causality, are fixed before candidate search and tested on predicted fields without reference solutions, including through an adversarial search. Audit results guide later proposals and model selection but are reported separately from validation error. Single-edit tests document reusable design changes. Four solid-mechanics problems of increasing complexity, from parametric elasticity to heterogeneous stiffness fields and cyclic plasticity with combined hardening, reveal causality, zero-input, and stress-bound violations in surrogates selected by error alone. In elastodynamics, two surrogates reach nearly equal error, but only the audit-enabled one is causal by construction. Audit-enabled surrogates pass the required checks at sampled inputs while matching or exceeding audit-disabled accuracy in most comparisons.
