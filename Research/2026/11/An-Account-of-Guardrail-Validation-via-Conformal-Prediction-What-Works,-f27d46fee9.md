---
title: "An Account of Guardrail Validation via Conformal Prediction: What Works, What Does Not"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37059"
tags: ["共形预测", "护栏分类器", "CHC"]
---

# An Account of Guardrail Validation via Conformal Prediction: What Works, What Does Not

用分裂共形半径认证护栏分类器，拆解认证有害覆盖率缺口来源，并显示增加攻击采样可提升CHC。

[阅读原文](https://arxiv.org/abs/2611.37059)

## 内容

arXiv:2611.37059v1 Announce Type: cross
Abstract: A guardrail classifier can be certified against a threat model measured from an attacker one can run, using a split-conformal radius, and scored by certified harmful coverage (CHC): of the harmful prompts the guard already fires on, the fraction it also certifies, at a fixed $5\%$ benign false-positive rate. On a public toxicity guard this reaches $0.374$, and we ask what the missing $0.626$ consists of. With an oracle difficulty estimate inside the radius, the certified set is exactly the set of prompts no sampled edit evades, so every fired prompt is certified, lost to the attacker, or lost to a loose difficulty estimate; a few certified prompts ($2.4\%$ at most) are evaded anyway, which is the conformal error budget. On two BERT-family toxicity guards the loose share is $1.4$ to $3.4$ times the attacker's. Measuring the difficulty with $8$ of the attacker's $32$ sampled edits raises CHC from $0.372$ to $0.455$ on the same $24$ remaining edits (paired difference $0.083$, $95\%$ CI $[0.019, 0.146]$, positive on all four seeds), recovering about a fifth of the loose share. When the guard changes, a certificate shared by every head in a feature space is valid and vacuous, since its radius equals the worst head's score. A certificate for a neighbourhood of the current head survives a change of loss and keeps little after retraining on resampled data. Certifying the maximum of several guards needs no union bound; it matches the depth a deployer would pick and adds nothing across re-fits of one head.
