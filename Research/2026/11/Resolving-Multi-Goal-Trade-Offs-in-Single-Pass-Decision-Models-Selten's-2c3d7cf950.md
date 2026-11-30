---
title: "Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36690"
tags: ["bartleby-1.2", "拒绝决策", "Lean验证"]
---

# Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal

用Selten抱负适应与Bartleby式弃权扩展为K+1类结果，解决单次决策模型的权衡瘫痪，Qwen3-0.6B改造版延迟30-33ms并附24条Lean定理。

[阅读原文](https://arxiv.org/abs/2611.36690)

## 内容

arXiv:2611.36690v1 Announce Type: new
Abstract: Single-pass decision models evaluate typed readout heads (choice, noul, score) in one O(1) forward pass. We prove and show empirically that training unconditioned heads under proper scoring rules over conflicting goals forces the Bayes-optimal predictor to average across latent priority orders (\hat{p}^\* \approx 0.50), inducing Trade-Off Paralysis and 0% policy steerability. Moreover, closed-simplex decoding (\sum\_{k=1}^K P(u\_k) = 1) forces execution of the lesser evil when every option is destructive.
We resolve both failures in bartleby-1.2 (Qwen3-0.6B, 30--33 ms latency) by operationalizing Selten's Aspiration Adaptation Theory (AAT) and the Bartleby refusal ("I would prefer not to") as a (K+1)-st abstention outcome when all candidates breach a survival floor (\hat{E}\_{k,m} < a\_m^{\min}). An epistemic-normative firewall decouples policy-invariant rubric prediction (\max |\Delta \hat{E}| = 0) from a 4-regime AAT Markov module and floor gate, backed by 24 machine-checked Lean 4 theorems. Across a frozen blind vault (N=200) and a 352-case Security Harness, a 4-stage ablation (Closed-K, Unconditioned K+1, Prompt-Conditioned K+1, bartleby-1.2) shows that unconditioned K+1 solves static traps (100% S1, 87.5% S2) but scores 0% on policy switches, while Prompt-Conditioned K+1 lacks a rubric firewall and trails bartleby-1.2 by +25 pp on unseen posture flips (97.9% vs. 72.9% S3) and floor shifts (50% vs. 25% S4; 100% vs. 90% Vault S4). On N=610 external cybersecurity items, bartleby-1.2 eliminates paralysis (0%)
