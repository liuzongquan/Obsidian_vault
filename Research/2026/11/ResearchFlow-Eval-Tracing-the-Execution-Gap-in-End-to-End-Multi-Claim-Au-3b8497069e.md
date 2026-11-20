---
title: "ResearchFlow-Eval: Tracing the Execution Gap in End-to-End Multi-Claim Autoresearch"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18088"
tags: ["ResearchFlow-Eval", "自动科研", "过程评估"]
---

# ResearchFlow-Eval: Tracing the Execution Gap in End-to-End Multi-Claim Autoresearch

提出多主张自动科研的分阶段细粒度评估框架，发现执行阶段普遍落后于设计规划。

[阅读原文](https://arxiv.org/abs/2610.18088)

## 内容

arXiv:2610.18088v3 Announce Type: replace
Abstract: Autoresearch systems increasingly undertake entire research projects. In practice, scientific research requires systems to pursue multiple interdependent claims through a continuous, multi-stage workflow and revise experiments as evidence accumulates. Existing evaluations of autoresearch systems, however, typically score isolated tasks or final artifacts, leaving these process-level capabilities largely unmeasured. We therefore introduce ResearchFlow-Eval, a fine-grained framework for assessing continuous scientific execution and iteration at both the stage and claim levels. Each evaluation is grounded in a published anchor paper, from which we derive stage-specific rubrics that decompose each research stage into dimensions and separately scored rubric items. Using these rubrics, we score each research stage and examine experimental execution in detail, focusing on multi-claim completion and revisions across attempts. We apply the evaluation framework to general-purpose agent harnesses, skill-augmented harnesses, and systems with research-specific orchestration. Averaged over two runs per system, each scored by two LLM judges, experimental execution lags behind design and planning for every evaluated system. Within execution, systems struggle to produce high-quality results and meet claim requirements, and repeated attempts rarely yield measurable improvements. Moreover, neither skill augmentation nor research-specific orchestration reliably yields higher scores. ResearchFlow-Eval thus extends autoresearch evaluation beyond isolated, single-objective runs to continuous workflows in which systems pursue multiple claims and refine their work across iterations.
