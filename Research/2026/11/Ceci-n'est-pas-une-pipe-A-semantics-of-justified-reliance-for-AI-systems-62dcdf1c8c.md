---
title: "Ceci n'est pas une pipe: A semantics of justified reliance for AI systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.09489"
tags: ["合理依赖", "语义", "运行时防护"]
---

# Ceci n'est pas une pipe: A semantics of justified reliance for AI systems

为AI系统提出“有据依赖”语义，区分可靠性与依赖正当性，并给出合并保持性与守卫可接受性的复杂度结论。

[阅读原文](https://arxiv.org/abs/2607.09489)

## 内容

arXiv:2607.09489v3 Announce Type: replace
Abstract: An AI agent may keep a successful check in context after an edit has invalidated its evidence. We give a semantics for specifying when a system may rely on a message and act on it. Reliability checks an asserted claim against accepted domain knowledge, sources, and messages in the selected context. Justified reliance additionally checks current evidence, authority, and the proposed world change. Relational component semantics and event traces represent nondeterministic outputs, iteration, and external changes. We characterise when merging claims preserves derivable conclusion classes, then construct the coarsest permitted quotient whose rules preserve the exact statuses of designated concrete claims. Construction is polynomial for unary rules; deciding even one permitted merge is coNP-complete for acyclic binary rules. This applies completeness and strong-preservation methods to the execution of quotiented rules. We also relate transition safeguards to runtime enforcement. Relative to a supplied set of possible worlds, a sound guard accepts an observation only when every matching world passes the checks. Exact acceptance requires observations that distinguish opposite-decision worlds; choosing sufficient services is NP-complete on explicit finite tables. A complete finite passport-renewal instance, Lean theorem encodings, Z3 instance checks, and an OCaml harness exercise the semantics. Domain knowledge, interpretation, source licenses, and policy remain application inputs.
