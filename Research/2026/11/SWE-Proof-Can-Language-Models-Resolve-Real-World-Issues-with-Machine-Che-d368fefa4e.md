---
title: "SWE-Proof: Can Language Models Resolve Real-World Issues with Machine-Checked Proofs?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.21190"
tags: ["SWE-Proof", "形式化验证", "BenchProofer"]
---

# SWE-Proof: Can Language Models Resolve Real-World Issues with Machine-Checked Proofs?

提出BenchProofer生成形式化验证的SWE-Proof，发现近三分之一通过测试的补丁存在反例。

[阅读原文](https://arxiv.org/abs/2609.21190)

## 内容

arXiv:2609.21190v3 Announce Type: replace-cross
Abstract: Ensuring the correctness of LLM-generated code is a core challenge for modern software engineering. Benchmarks for agentic code generation check correctness with held-out test suites, which are inherently incomplete and increasingly susceptible to memorization. Formal verification avoids both problems, but existing work covers only standalone tasks whose specifications are given as input, not real issues, which touch large repositories and state intent in vague natural language. We present BenchProofer, a pipeline that turns a coding task with a known correct patch into a formally verified one: it writes a specification for the new code, summarizes the existing functions that code calls with axioms, and admits an instance only after mechanical and adversarial gates agree. Applying it to SWE-bench Verified yields SWE-Proof, 500 real issues whose correctness is formally verified rather than tested, and it extends to SWE-bench Pro. Evaluating Claude Opus 4.8, we find that verification catches what tests miss: nearly a third of test-passing patches admit counterexamples, which a structured natural-language specification does not fix, while a correct formal one lifts resolution from 85% to 95%. Writing that specification is the hard part: an agent that must write its own gains nothing over an unaided baseline, and only 56% of those specifications pass our audit. The usual failure is faithfulness, where a specification constrains part of the required behavior and leaves the rest free. Specification quality also tracks the outcome, failing on 92% of unresolved instances against 51% of resolved ones, making faithful specification synthesis a concrete open problem. Code is available at https://github.com/amazon-science/BenchProofer.
