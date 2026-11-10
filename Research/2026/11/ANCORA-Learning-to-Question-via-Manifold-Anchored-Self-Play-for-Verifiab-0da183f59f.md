---
title: "ANCORA: Learning to Question via Manifold-Anchored Self-Play for Verifiable Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.27644"
tags: ["ANCORA", "自博弈", "可验证推理"]
---

# ANCORA: Learning to Question via Manifold-Anchored Self-Play for Verifiable Reasoning

提出ANCORA开放课程自博弈，让策略出题-解题并利用验证器反馈，Dafny2Verus pass@1升至81.5%。

[阅读原文](https://arxiv.org/abs/2604.27644)

## 内容

arXiv:2604.27644v3 Announce Type: replace-cross
Abstract: We propose a paradigm shift toward open-ended curriculum self-play: rather than learning to answer on a fixed prompt set, a unified policy learns to question: generating verifiable problems, solving them, and turning verifier feedback into self-improvement. We introduce ANCORA, in which the policy alternates between a Proposer that synthesizes novel specifications and a Solver that produces verified solutions, anchored by three mechanisms: a two-level group-relative update coupling Proposer advantages across specifications with Solver advantages across solution attempts; iterative self-distilled SFT projecting the base model onto its valid-output manifold before RL; and a UCB-guided Curriculum DAG whose policy-induced problem set can provably expand under self-composition. Without these stabilizers, sparse verifier feedback drives Proposer collapse even under MLRL-aligned rewards; with them, ANCORA bootstraps a verifiable curriculum from curated seeds. Instantiated in Verus, ANCORA lifts Dafny2Verus pass@1 from a 26.6% SFT baseline to 81.5% in test-time training (TTT, 0-shot), outperforming PSV self-play (1-shot) by 15.8 points; in a transfer setting, training from Dafny2Verus seeds yields 36.2% and 17.2% pass@1 on MBPP and HumanEval.
