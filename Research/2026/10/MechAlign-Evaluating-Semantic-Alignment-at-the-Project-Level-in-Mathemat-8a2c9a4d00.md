---
title: "MechAlign: Evaluating Semantic Alignment at the Project Level in Mathematical Formalization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35269"
tags: ["MechAlign", "Lean形式化", "语义对齐"]
---

# MechAlign: Evaluating Semantic Alignment at the Project Level in Mathematical Formalization

提出项目级语义对齐评审框架MechAlign及依赖抽取工具LeanTrace，并发布含501条claim-陈述-上下文三元组的LeanReviewBench。

[阅读原文](https://arxiv.org/abs/2610.35269)

## 内容

arXiv:2610.35269v1 Announce Type: new
Abstract: Lean verifies that a formal proof establishes its stated proposition under declared assumptions, but does not check whether that proposition faithfully expresses the mathematical claim in a manuscript. Assessing this correspondence requires interpreting the main theorem through its project dependencies, which may be scattered throughout a large development. We introduce MechAlign, a framework for project-level semantic alignment review that combines formal dependency extraction with LLM-based assessment. Its extraction tool, LeanTrace, constructs a statement dependency graph from elaborated declarations, retaining definition bodies and structure constraints while excluding proof bodies and stopping at an explicit library boundary. The reviewer uses this context to investigate alignment and report discrepancies with localized evidence. We conduct a preliminary review of 201 main results from 173 OpenAI Math projects, using supplied informal descriptions and available paper context. A hyperbolic-group case illustrates how dependency inspection localizes a missing dimensional constraint relative to the manuscript, consistent with the upstream declaration of formalization scope. We also construct LeanReviewBench, comprising 501 fixed claim-statement-context triples from OpenAI Math, Fermat's Last Theorem, and Kakeya, with description provenance recorded. The resource supports controlled comparisons of more project-level semantic alignment evaluations.
