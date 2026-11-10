---
title: "DAPS: Dependency-Aware Premise Selection for LLM Theorem Proving"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41536"
tags: ["DAPS", "前提选择", "Lean 4"]
---

# DAPS: Dependency-Aware Premise Selection for LLM Theorem Proving

提出依赖感知前提选择器DAPS，利用Lean Blueprint和Mathlib4依赖，在Mathlib4-Heldout上Recall@16达78.74，并提升Goedel-Prover的Pass@4。

[阅读原文](https://arxiv.org/abs/2610.41536)

## 内容

arXiv:2610.41536v2 Announce Type: replace-cross
Abstract: LLM-based theorem proving in Lean 4 has advanced rapidly, but provers are difficult to leverage newly contributed lemmas, because retrieval skews toward popular foundational lemmas, leaving the right premises buried among hundreds of thousands of candidates. Existing neural selectors rank candidates by semantic similarity, with three intrinsic limitations: frequency-skewed retrieval, isolated pairwise ranking, and degradation on out-of-distribution queries such as competition problems and informal language. Given that mathematics is structured by dependencies rather than similarities, we restore this signal to both the training data and the model. We curate two underused dependency resources. We conduct the first systematic mining of 53 Lean Blueprint projects, a previously untapped corpus of 3,805 manually curated informal+formal nodes that capture rare, research-level premises absent from Mathlib4. We further pair it with the extraction of comprehensive, typed, multi-level Mathlib4 dependencies. We then introduce DAPS, a dependency-aware premise selector with a structural neighborhood encoder, a group-level contrastive objective, and a Mathlib-then-Blueprint adaptation procedure. DAPS reaches 78.74 Recall@16 on Mathlib4-Heldout (+11.41 over the strong selector LeanHammer) and widens the margin to 7xrecall on competition-style queries. Downstream, its selected premises raise Goedel-Prover-V2-8B Pass@4 on miniF2F-test from 49.90 to 54.03 and improve all four general-purpose LLMs on the informal IMO-ProofBench (up to +11.4% relative). Project page: https://daps-eth.github.io/.
