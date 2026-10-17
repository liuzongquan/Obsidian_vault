---
title: "Evolving Together, Failing Apart: The Skill-Policy Co-evolution Trap in Self-Improving Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20845"
tags: ["CODA", "技能漂移", "自进化Agent"]
---

# Evolving Together, Failing Apart: The Skill-Policy Co-evolution Trap in Self-Improving Agents

论文揭示技能-策略共进的漂移盲点并提出 CODA 审计协议，最差情况成功率比峰值低 5–13 个百分点。

[阅读原文](https://arxiv.org/abs/2610.20845)

## 内容

arXiv:2610.20845v1 Announce Type: new
Abstract: Skill-policy co-evolution, in which an agent's policy model and its skill bank improve each other during training, is a promising paradigm for self-improving agents. Current evaluations score the co-evolved policy on the final bank it trained with (the delivered bank). After deployment, however, skills may be rewritten, added or removed more frequently than the policy model is retrained, leaving the policy to operate on a drifted skill bank that neither the training objective nor existing evaluation protocols address. In this paper, we first establish, through theoretical and empirical analysis, that the fragility hidden by this blind spot is not incidental. The acceptance rule these methods share (cooperative acceptance) ties a policy's competence to the bank it co-evolved with, leaving it fragile once skills drift, regardless of the implementation; empirically, sensitivity to skill drift grows as co-evolution training proceeds. We therefore introduce the CO-evolution Drift Audit (CODA), a deployment-oriented evaluation protocol that simulates skill drift and, alongside success rate under worst-case drift, introduces two new metrics: a consistency rate under meaning-preserving edits and a resistance rate to corrupted skills. Across four co-evolution methods and five benchmarks (six settings), worst-case success is 5-13 points below the peak measured for each delivered pair, erasing 52-93% of the delivered bank's gain over the no-skill baseline. CODA thus reframes the target of co-evolution, from peak performance on the co-evolved bank to the ability to harness skills however they evolve, and provides a shared standard against which future methods can be audited.
