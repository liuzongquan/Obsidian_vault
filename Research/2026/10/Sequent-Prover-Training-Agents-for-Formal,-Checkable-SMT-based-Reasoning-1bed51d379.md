---
title: "Sequent-Prover: Training Agents for Formal, Checkable SMT-based Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15258"
tags: ["Sequent-Prover", "SMT-LIB", "形式推理"]
---

# Sequent-Prover: Training Agents for Formal, Checkable SMT-based Reasoning

提出Sequent-Prover智能体家族，用SMT-LIB草稿本和Z3验证，4B模型准确率从85.6%升至97.0%，减少SMT调用。

[阅读原文](https://arxiv.org/abs/2610.15258)

## 内容

arXiv:2610.15258v1 Announce Type: cross
Abstract: We introduce Sequent-Prover, a family of verifier-using language-model agents, and the post-training framework that produces them. Agents reason in an executable SMT-LIB scratchpad: they write complete SMT-LIB programs, query Z3 across turns, inspect solver feedback, repair formalizations, and terminate with an explicit answer. Our recipe, verifier-conditioned trajectory distillation, bootstraps from a noisy teacher proposal policy by sampling multi-turn trajectories, retaining the successful tail that is correct, non-trivial, grounded, and executable, then applying supervised fine-tuning and trajectory-level preference optimization. Because solver success alone does not guarantee semantic faithfulness, we evaluate task accuracy, k-sample reliability, and SMT program quality. Across 37 benchmarks and 7,254 problems per model family, post-training raises the 4B model's per-attempt accuracy from 85.6% to 97.0% and four-sample all-correct reliability (pass^4}) from 64.1% to 91.7%. It also reduces average SMT calls from 4.10 to 2.52 and tokens per attempt from 18.97k to 12.72k. Sequent-Prover agents give answers backed by executable formal artifacts.
