---
title: "VALCON: Benchmarking and Enhancing Value Consistency in Large Language Models via Dual-Role Variation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21304"
tags: ["VALCON", "价值一致性", "双角色"]
---

# VALCON: Benchmarking and Enhancing Value Consistency in Large Language Models via Dual-Role Variation

提出VALCON双角色变化框架评测LLM生成与评价角色间的价值一致性，发现28个模型普遍存在跨角色不一致并给出表征干预。

[阅读原文](https://arxiv.org/abs/2610.21304)

## 内容

arXiv:2610.21304v1 Announce Type: new
Abstract: Current value alignment evaluations for large language models (LLMs) heavily rely on output compliance, overlooking whether LLMs maintain value consistency when alternating between generator and evaluator roles. Such consistency is increasingly important because modern LLM agents and alignment pipelines often rely on the same LLM to both generate actions and evaluate their acceptability. To mitigate this limitation, we propose VALCON, a role-driven data construction framework that operationalizes value consistency into three benchmark suites (VAB-Consistency, VAB-Boundary, VAB-Challenge) via dual-role variation. By systematically pairing an LLM's generative behavior with its evaluative judgments under identical principles, VALCON synthesizes target evaluation data that exposes hidden value discrepancies. Experiments on 28 LLMs reveal pervasive cross-role inconsistency: models with highly compliant outputs frequently fail to align their judgments with their own generations. To understand and address this gap, we perform mechanistic probing that uncovers a role-dependent representational decoupling associated with this behavioral asymmetry. Guided by these insights, we propose a representation-directed intervention that effectively mitigates consistency failures. Our work establishes value consistency as a distinct alignment dimension and provides a complete evaluation-analysis-mitigation pipeline. Code and data are available at https://github.com/tjunlp-lab/VALCON.
