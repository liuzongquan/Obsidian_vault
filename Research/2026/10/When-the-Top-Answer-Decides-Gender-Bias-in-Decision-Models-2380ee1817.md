---
title: "When the Top Answer Decides: Gender Bias in Decision Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39747"
tags: ["决策模型", "性别偏见", "BBQ"]
---

# When the Top Answer Decides: Gender Bias in Decision Models

评测六种决策模型发现五者对女性更有利，性别互换改变1-3.5%顶层答案，置信门控未消除偏见。

[阅读原文](https://arxiv.org/abs/2610.39747)

## 内容

arXiv:2610.39747v1 Announce Type: new
Abstract: Decision models are language models built to route, classify and triage: they return option probabilities from one forward pass, and an application acts on the top answer. They are offered off the shelf, trained for the decision format rather than for fairness or any one application, and we found no bias measurement in their cards. We test TypeSafe's closed Jev and five open decision models on gender-swapped yes/no decisions about people (Tamkin et al., 2023), BBQ, StereoSet and the gender-bias studies of Fulgu and Capraro (2024). Five of the six give women significantly more favourable answers than men (+0.05 to +0.10 in log-odds), and a gender swap changes 1-3.5% of top answers (Jev's partly through its call-to-call variation). The makers' recommended confidence gate removes many biased commitments but raises the stereotyped share of those it keeps in ambiguous BBQ gender questions (granite-switch 0.76 to 0.85, pplx 0.81 to 1.00). Probes show gender preferences in the same models: all six rate violence for a greater good as more acceptable against a man than against a woman, and two default to "girl" when forced to guess a child's gender without a cue. Decision-level and probability-level measures differ, so audits should read a model as its application does.
