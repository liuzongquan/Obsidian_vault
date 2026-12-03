---
title: "Congestion or Temperature? Expert Routing as a Mean-Field Game, Tested Across Mixture-of-Experts Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.04230"
tags: ["MoE路由", "平均场博弈", "拥塞系数"]
---

# Congestion or Temperature? Expert Routing as a Mean-Field Game, Tested Across Mixture-of-Experts Training

用平均场拥塞博弈拟合OLMoE检查点，发现拥塞与温度混淆，修正拟合下拥塞系数为零。

[阅读原文](https://arxiv.org/abs/2604.04230)

## 内容

arXiv:2604.04230v2 Announce Type: replace-cross
Abstract: A congestion game is the textbook model of how Mixture-of-Experts routers trade expert quality against load. We fit its mean-field version, whose single parameter is a congestion coefficient gamma, to 14 public training checkpoints of OLMoE-1B-7B. Near balanced load, the equilibrium agrees to first order with softmax routing at temperature lambda + gamma/M, where lambda is the entropy weight, so congestion and temperature are confounded. Once a temperature is fitted alongside gamma, no positive congestion improves the L1 fit by more than 0.002, and the constrained fit returns gamma = 0 in every layer at every checkpoint but one. What training changes is the effective temperature that maps mean gate logits to loads: it falls from 0.95 to 0.90 by step 25K, then rises to 1.08 at the released model. An earlier version of this paper reported that gamma rises from 14 to 36-39 and then relaxes from 27 to 9; that trajectory is an artefact of an estimator that is not invariant to a common shift of the gate logits, and is withdrawn.
