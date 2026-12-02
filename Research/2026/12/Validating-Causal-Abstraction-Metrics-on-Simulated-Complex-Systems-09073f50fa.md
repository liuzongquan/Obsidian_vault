---
title: "Validating Causal Abstraction Metrics on Simulated Complex Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00267"
tags: ["因果抽象", "CAE", "干预"]
---

# Validating Causal Abstraction Metrics on Simulated Complex Systems

构建十个复杂系统基准比较三十余种因果抽象度量，提出带忠实性检验的CAE连续有效性指标。

[阅读原文](https://arxiv.org/abs/2607.00267)

## 内容

arXiv:2607.00267v2 Announce Type: replace-cross
Abstract: A central goal of science is to produce valid explanations of complex systems: high-level causal accounts that faithfully reflect the behavior of lower-level mechanisms. Yet no consensus exists on how to measure whether a proposed high-level explanation is actually valid. We introduce a benchmark of ten complex systems spanning both discrete and continuous state spaces, as well as static and dynamical regimes, each equipped with consensual ground-truth causal explanations and invalid contrastive conditions. Within a unified causal abstraction framework, we systematically evaluate over thirty candidate metrics drawn from observational, functional, information-theoretic, and causal families. Our results show that only the latter reliably discriminates valid from invalid abstractions, and only when incorporating faithfulness testing over unmapped variables. Building on these findings, we introduce the Causal Abstraction Error (CAE), a continuous validity metric with an explicit faithfulness test, which passes all discrimination tests across every system and can converge with as few as 30 sampled interventions. We offer it as a general-purpose metric for the discovery and validation of high-level explanations.
