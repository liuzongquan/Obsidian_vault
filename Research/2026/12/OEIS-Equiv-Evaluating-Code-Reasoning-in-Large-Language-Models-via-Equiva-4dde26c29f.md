---
title: "OEIS-Equiv: Evaluating Code Reasoning in Large Language Models via Equivalence Proofs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39250"
tags: ["OEIS-Equiv", "Lean 4", "代码推理"]
---

# OEIS-Equiv: Evaluating Code Reasoning in Large Language Models via Equivalence Proofs

发布OEIS-Equiv，用200个Lean 4等价性证明任务评测代码推理，DeepSeek-V4-Pro未证出任何一对。

[阅读原文](https://arxiv.org/abs/2611.39250)

## 内容

arXiv:2611.39250v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to turn natural language into code. But does this mean LLMs can reason about code? Existing evaluations can hardly tell, because most use familiar code and check only answers. We therefore turn to code that is valid but unfamiliar. We pair a program found by automated search, written in a Lean 4 domain-specific language, with one that an LLM generated for the same integer sequence. We then ask models to prove the two equivalent. Accordingly, we introduce OEIS-Equiv: 200 such tasks, each with a Lean-verified reference proof. DeepSeek-V4-Pro, which wrote all the LLM-generated programs, proves no pair equivalent, even after reasoning for tens of thousands of tokens per task. No other model proves more than a few. Even on tasks that a single line of automated tactics can prove, most are proved by no model. Thus, for LLMs, writing correct code and reasoning about code are not the same thing.
