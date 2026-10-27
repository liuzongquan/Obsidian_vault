---
title: "Principia: Test-Time Hypotheses to Principle Construction for Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32195"
tags: ["Principia", "假设到原理", "科学发现"]
---

# Principia: Test-Time Hypotheses to Principle Construction for Scientific Discovery

提出测试时构建并迭代修正科学原理的LLM框架，在分子优化、蛋白工程等基准上优于经验摘要基线。

[阅读原文](https://arxiv.org/abs/2610.32195)

## 内容

arXiv:2610.32195v1 Announce Type: cross
Abstract: Scientific discovery requires identifying the scientific principles underlying observed phenomena to guide further investigation. As these empirical principles are often unknown in complex discovery processes, they are constructed via a hypotheses-to-principle pipeline to obtain recurring causalities from progressively accumulated observations during test-time discovery. However, constructing this knowledge requires substantial domain expertise, time, and effort, making this translation stage a bottleneck for scientific discovery. To address this limitation, we propose Principia, an LLM-based framework that constructs and continually refines scientific principles at test time. Drawing on how human researchers develop principles, Principia forms comparative causal hypotheses from related inputs and their observed outcomes, then synthesizes recurring relationships across these hypotheses into inductive principles. By applying the constructed hypotheses and inductive principles to the task, it obtains new observations, revises the hypotheses used based on these new observations, and reconstructs principles from the updated hypotheses, allowing scientific knowledge to continuously evolve throughout test-time discovery. Across benchmarks spanning molecular optimization, protein engineering, gene perturbation, and molecular property prediction, Principia outperforms baselines relying on internal knowledge, external sources, or experience summaries, while generating principles that are plausible and consistent with the scientific literature, demonstrating its effectiveness in constructing and refining task-specific hypotheses and principles at test time for scientific discovery. Our code is available at https://github.com/DongkiKim95/Principia.
