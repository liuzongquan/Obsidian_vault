---
title: "CoMoFlow: Controllable Protein Conformational Ensemble Generation via Explicit Collective-Mode Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09548"
tags: ["CoMoFlow", "蛋白质构象", "流匹配"]
---

# CoMoFlow: Controllable Protein Conformational Ensemble Generation via Explicit Collective-Mode Modeling

提出CoMoFlow显式建模集体运动模式并以SE(3)流匹配生成可控蛋白质构象集合，在ATLAS等测试中优于强基线。

[阅读原文](https://arxiv.org/abs/2611.09548)

## 内容

arXiv:2611.09548v1 Announce Type: new
Abstract: Protein conformational ensemble generation aims to efficiently characterize the structural variations accessible to a protein beyond a single static structure. Recent flow-based methods efficiently generate conformational ensembles, but they model coordinated structural variation implicitly, which can limit ensemble fidelity and hinder direct control. To address this limitation, we propose CoMoFlow, a controllable framework for generating protein backbone conformational ensembles by explicitly modeling collective variation. CoMoFlow constructs protein-specific collective modes from the equilibrium structure, learns the distribution of their coefficients across the molecular dynamics (MD) ensemble, and uses sampled collective variations to guide SE(3) flow matching through feature conditioning and prior recentering. Experiments on ATLAS and de novo proteins show that CoMoFlow improves reconstruction of MD conformational distributions and coordinated structural variation relative to strong flow-based baselines, while enabling direct control over targeted conformational changes.
