---
title: "Repairing LLM-Generated Specifications with Deterministic Diagnosis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22568"
tags: ["DRAGO", "规范修复", "形式化验证"]
---

# Repairing LLM-Generated Specifications with Deterministic Diagnosis

DRAGO用确定性诊断替代无依据批评修复LLM生成的规范，回归率降至1.3%，答案准确率提升12.9点。

[阅读原文](https://arxiv.org/abs/2610.22568)

## 内容

arXiv:2610.22568v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly used as formalizers: given a reasoning problem expressed in natural language, they produce a formal specification that a symbolic solver can then solve, with guarantees relative to that specification. Many specifications are runnable yet semantically wrong, encoding incorrect constraints, domains, objectives, predicates, or goals, and solver-error feedback dries up once execution succeeds. Purely LLM-based diagnosis, lacking a formal ground truth, often fails to spot these errors, and its ungrounded critiques cause regressions in 11.8% of initially correct specifications in our experiments. We propose DRAGO, a repair framework that replaces this ungrounded critique with deterministic, formalism-specific diagnosis, and retains a rewrite only when the diagnosed error weight strictly decreases under a reference-free acceptance predicate. Across five benchmarks spanning logical reasoning (SMT-LIB2), constraint programming (MiniZinc), and planning (PDDL), DRAGO cuts regressions by nearly an order of magnitude, to 1.3%, while improving answer accuracy by 12.9 percentage points over zero-shot formalization and 8.7 percentage points over LLM-diagnostic repair, averaged across benchmarks. We also uncover two rendering defects in Planetarium that cause 50% (3,086 instances) of its floor-tile split to be inconsistent with the reference formalizations, and release a corrected split.
