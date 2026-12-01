---
title: "SCOPE-DT: Dependency-Aware Authority Containment and Recovery for Agentic Digital Twins"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38064"
tags: ["SCOPE-DT", "数字孪生", "依赖收敛"]
---

# SCOPE-DT: Dependency-Aware Authority Containment and Recovery for Agentic Digital Twins

SCOPE-DT用依赖感知收敛与按epoch执行许可控制智能体数字孪生，不安全执行率降至0.66%-0.94%。

[阅读原文](https://arxiv.org/abs/2611.38064)

## 内容

arXiv:2611.38064v1 Announce Type: cross
Abstract: Agentic digital twins require execution authority that adapts to dependency failures without unnecessarily suspending independent operations. This paper presents SCOPE-DT, a framework that integrates dependency-aware containment, epoch-bound execution permits, and incident-specific recovery obligations. Action requirements address mandatory, alternative, and quorum dependencies, while recovery processes separate evidence renewal, compensation, and reconciliation from normal execution. Across 288 evaluation runs spanning three domains and eight incident scenarios, SCOPE-DT recorded mean unsafe execution rates of 0.66% to 0.94% per proposal and completed 96.35% to 96.69% of unaffected safe proposals. The mean premature restoration rate was 0.93%, compared with 5.22% for full policy reevaluation. Permit tests and sensitivity analysis revealed residual enforcement failures and reliance on accurate dependency records. Cost-function estimates indicate lower reassessment costs than full policy reevaluation for larger graph sizes. These results support selective containment and obligation-guided recovery while highlighting remaining deployment challenges.
