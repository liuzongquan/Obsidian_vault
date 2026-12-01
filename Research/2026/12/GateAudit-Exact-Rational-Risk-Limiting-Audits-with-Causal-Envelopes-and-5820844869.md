---
title: "GateAudit: Exact-Rational Risk-Limiting Audits with Causal Envelopes and Adaptive Re-Anchoring for Executable Agent Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39541"
tags: ["GateAudit", "风险限制审计", "Agent评测"]
---

# GateAudit: Exact-Rational Risk-Limiting Audits with Causal Envelopes and Adaptive Re-Anchoring for Executable Agent Evaluation

提出GateAudit精确有理数审计框架，在SWE-bench等评测中减少54%-87%的执行单元。

[阅读原文](https://arxiv.org/abs/2611.39541)

## 内容

arXiv:2611.39541v1 Announce Type: new
Abstract: Selecting the best agent among $M$ candidates across $N$ executable tasks (AppWorld, SWE-bench, EvalPlus) nominally requires $NM$ stateful rollouts. Fixed-budget evaluators (PULSE, UCB-E, Sequential Halving) lack anytime $\delta$-stopping guarantees, fixed-anchor risk-limiting audits (RLAs) lose efficiency when proxies invert rankings, and confidence-sequence bandits (WOR-CS LUCB) pay an $M$-way union bound while ignoring execution causality. We introduce GateAudit, a finite-sample, exact-rational framework certifying the exact tie-broken winner of a realized envelope-admissible matrix at risk $\delta \in (0,1)$ via: (i) CPPS-Mix, an exact-rational 4-point mixture supermartingale over Lazy-Row and Atomic-Cell units with zero $(M-1)$ union bound; (ii) engine-agnostic causal envelope tightening for prefix-invariant step-$K$ halting (CPPS-HC) and subset tests (CPPS-OC), paired with a frequentist hypergeometric Envelope Spot-Check; and (iii) GateAudit-Unified, combining multiplicity-free Phase A ($\delta\_1 = 4\delta/5$) with conditional Phase B survivor re-anchoring ($\delta\_2 = \delta/5$). Across 40 real SWE-bench Verified runs (counterfactual truncation), EvalPlus, and live AppWorld evaluations on three GPUs (Qwen3-8B plus two zero-signal Llama-3.1 tie-break runs), GateAudit cuts oracle/continuation cells 54%-87% at $K=40$/EvalPlus (6.6%-83.6% across $K \in \{10, 15, 20, 40\}$; 1.33x-3.60x fewer than Native PULSE CI-stop+Env at $M=12$, 0.99x-1.66x at $M=4$), caps worst-case empirical regret vs. min(CPPS-Mix, WOR-CS+Env) at 8.8%, and cuts live GPU wall-clock 19.8% vs. Stage-0 H100 E1 (~21%-24% order-adjusted on A100) while respecting $\delta=5\%$ on all well-specified deterministic envelopes.
