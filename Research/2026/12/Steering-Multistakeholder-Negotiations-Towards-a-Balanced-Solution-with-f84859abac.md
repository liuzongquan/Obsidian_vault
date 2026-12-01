---
title: "Steering Multistakeholder Negotiations Towards a Balanced Solution with LLM Agents: A Food Safety Case Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38305"
tags: ["LLM谈判", "Nash议价", "食品安全"]
---

# Steering Multistakeholder Negotiations Towards a Balanced Solution with LLM Agents: A Food Safety Case Study

提出LLM多利益方谈判管线，在食品安全标准案例中从公共陈述提取偏好并引导至NBS。

[阅读原文](https://arxiv.org/abs/2611.38305)

## 内容

arXiv:2611.38305v1 Announce Type: new
Abstract: Risk negotiations require stakeholders to translate heterogeneous, plain-text arguments into agreements that balance conflicting interests, yet these agreements are not necessarily checked against more formal benchmarks. We present a large language model (LLM)-based pipeline that links natural-language negotiation to benchmarks from game theory. The pipeline (i) derives stakeholder preference profiles from public statements made during public preliminary discussions using structured output extraction with LLMs and constrained Monte Carlo sampling, (ii) identifies the minimal profile adjustment needed to make a Nash Bargaining Solution (NBS) feasible, and (iii) supports negotiations between LLM agents representing real stakeholders using shared Bayesian opponent models. These models translate public statements into quantitative evidence, estimate each negotiation package's acceptability to every party and suggest interactions that maximize information gain. We tested the pipeline in negotiations on a food safety criterion for Campylobacter spp. in broiler meat. In a previous in-person seminar, stakeholders reached consensus on this criterion, although their stated preferences did not admit NBS. The automated pipeline independently captured most participant-provided preferences (75 of 84) and reproduced this infeasibility. Subsequent adaptation analysis identified a narrow deadlock that could be resolved between two stakeholders and in the follow-up simulated negotiations, the agents reached the NBS in 13 of 28 runs. Analysis of the unsuccessful runs indicated that moderator influence and coalition formation, rather than insufficient information, prevented the agents from reaching NBS. The pipeline thus offers a traceable way to anticipate disagreement, quantify the compromises needed and guide negotiations towards a balanced solution.
