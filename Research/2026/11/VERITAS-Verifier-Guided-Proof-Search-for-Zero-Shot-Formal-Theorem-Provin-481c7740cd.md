---
title: "VERITAS: Verifier-Guided Proof Search for Zero-Shot Formal Theorem Proving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19399"
tags: ["VERITAS", "Lean证明搜索", "miniF2F"]
---

# VERITAS: Verifier-Guided Proof Search for Zero-Shot Formal Theorem Proving

提出利用Lean错误信息与已验证部分证明的零样本证明搜索，miniF2F达86.9%。

[阅读原文](https://arxiv.org/abs/2606.19399)

## 内容

arXiv:2606.19399v2 Announce Type: replace-cross
Abstract: LLM-based formal provers often collapse the verifier's output into a pass/fail bit. We present VERITAS, a zero-shot framework that feeds what Lean reports (error messages with their position, verified partial proofs, and remaining goals) back into proof search. Phase 1 samples N whole proofs; Phase 2 searches a tree of verified partial proofs with a Tactician, automated step repair, a Critic that ranks states and allocates the budget, and a Retriever. On miniF2F test, VERITAS solves 86.9% with Claude Haiku 5.5 and 82.8% with GPT-6 Luna, against 71.7% and 61.1% for Best-of-5 sampling, and solves more theorems than three re-implemented feedback baselines at a third to a half of their search cost. We also evaluate on 55 combinatorics problems of CombiBench and release code and run logs at https://github.com/CoderDoge1108/VERITAS.
