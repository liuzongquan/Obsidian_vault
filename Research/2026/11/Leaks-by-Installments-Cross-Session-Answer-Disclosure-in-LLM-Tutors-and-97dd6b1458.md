---
title: "Leaks by Installments: Cross-Session Answer Disclosure in LLM Tutors and a Ledger-Based Defense"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31429"
tags: ["跨会话泄露", "披露台账", "LLM辅导"]
---

# Leaks by Installments: Cross-Session Answer Disclosure in LLM Tutors and a Ledger-Based Defense

提出按学习者维护持久披露台账，按结果值与解答结构匹配拦截回复，改数变体题目泄露率在模拟中由100%降至10.6%。

[阅读原文](https://arxiv.org/abs/2611.31429)

## 内容

arXiv:2611.31429v1 Announce Type: cross
Abstract: Tutors built on large language models (LLMs) are told not to give away answers, but a learner does not have to ask for the answer all at once. Existing safeguards judge each reply within the current conversation, so a learner can open a new session, reword the problem, or request a worked solution to the same problem with different numbers. We call this cross-session disclosure and propose a defense: a persistent, per-learner disclosure ledger. For every problem a learner brings, the system builds a typed solution graph. Before a reply is released, a gate matches the reply's own content, not the learner's wording, against the ledger by result values and by type-labeled solution structure, then computes which steps the learner could now derive. The reply is withheld if that set reaches the final answer or exceeds a budget. In a simulation of 3,000 problems, the ledger reduced leakage through renumbered practice variants from 100% to 10.6% while honest learners completed 94-99.5% of problems. With two real LLM tutors (Qwen2.5-3B-Instruct and Phi-3.5-mini-instruct) on 60 problems, leakage through renumbered variants fell from 0.58 to 0.08 and from 1.00 to 0.18, with 98% honest completion. The ledger did not reduce split requests beyond a per-session gate in the live runs. All acceptance criteria were fixed before each run.
