---
title: "FormalWeaver: Dependency-Aware Translation of Formal Repositories at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40218"
tags: ["FormalWeaver", "Coq转Lean", "形式化仓库"]
---

# FormalWeaver: Dependency-Aware Translation of Formal Repositories at Scale

提出依赖感知形式仓库翻译流水线，将Flocq移植为5075项、19万行的Lean库FloatSpec。

[阅读原文](https://arxiv.org/abs/2611.40218)

## 内容

arXiv:2611.40218v1 Announce Type: cross
Abstract: AI agents are increasingly capable of generating formal code and proofs under given specifications, but repository construction requires coherence of specifications and proofs across dependencies, beyond isolated theorem completion. Existing evaluations largely focus on declaration-level success and therefore do not directly measure whether an agent can preserve source coverage, specification semantics, and proof correctness together while growing an integrated repository. We study this gap through formal repository translation, where the task is to translate formal source repositories into another formal language. We introduce FormalWeaver, a source-grounded pipeline that translates dependency-ready items against frozen upstream representations and interfaces, with compiler-guided repair scoped to the current item. Applied to Flocq, a Coq library for floating-point reasoning, the pipeline produces FloatSpec, a Lean port with 58 core files, 5,075 indexed items, and 194,704 lines of Lean code. We further conduct controlled experiments comparing FormalWeaver with different translation strategies on submodules of the Flocq translation task. We evaluate two aspects in sequence: whether a translation compiles and, for those that compile, whether it is semantically aligned with the source. Their conjunction defines translation accuracy. The results show that FormalWeaver substantially improves translation accuracy over simpler translation strategies.
