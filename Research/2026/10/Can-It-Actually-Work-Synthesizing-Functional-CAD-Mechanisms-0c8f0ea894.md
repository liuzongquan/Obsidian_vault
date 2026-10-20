---
title: "Can It Actually Work? Synthesizing Functional CAD Mechanisms"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26861"
tags: ["FunCADBench", "CAD设计", "物理仿真"]
---

# Can It Actually Work? Synthesizing Functional CAD Mechanisms

提出FunCAD-Harness与FunCADBench，用仿真反馈修正CAD设计，覆盖46个机构族的多步操作。

[阅读原文](https://arxiv.org/abs/2610.26861)

## 内容

arXiv:2610.26861v1 Announce Type: cross
Abstract: While LLM agents can generate visually plausible CAD assemblies, these designs often fail to fulfill their intended physical functions. We study functional CAD design, a setting where agents interpret underspecified requests to construct and iteratively revise mechanisms that satisfy functional requirements in physical simulation. Verifying these requirements is nontrivial: different candidate mechanisms may realize the same function through entirely different components, controls, and operating sequences. To bridge this gap, we propose FunCAD-Harness, a framework that translates abstract requirements into candidate-specific physical tests and uses simulation feedback to guide design revisions. To systematically evaluate this capability, we introduce FunCADBench, a benchmark spanning 46 mechanism families with interdependent and multi-step operations. Experiments across frontier LLM agents show that FunCAD-Harness exposes subtle mechanical failures invisible to visual inspection, substantially improving functional success rates over standard simulation-augmented baselines. Ultimately, our work marks a step toward CAD agents capable of translating human intent into working mechanisms.
