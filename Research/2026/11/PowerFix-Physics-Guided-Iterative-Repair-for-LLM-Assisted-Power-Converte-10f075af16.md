---
title: "PowerFix: Physics-Guided Iterative Repair for LLM-Assisted Power Converter Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33712"
tags: ["PowerFix", "电源设计", "物理引导修复"]
---

# PowerFix: Physics-Guided Iterative Repair for LLM-Assisted Power Converter Design

提出物理引导的迭代修复框架修复未通过验证的电源变换器设计，在96个flyback任务上验证修复成功率78.7%，优于最强基线30.1%。

[阅读原文](https://arxiv.org/abs/2611.33712)

## 内容

arXiv:2611.33712v1 Announce Type: new
Abstract: Large language model (LLM) agents are increasingly being explored for automated engineering design. However, repairing power-converter designs that fail engineering validation remains challenging: the system must identify physical causes, locate responsible design variables, and resolve violations without compromising other constraints. We introduce PowerFix, a physics-guided iterative repair framework that converts validation failures into structured diagnoses and executable patches while preserving topology and design requirements. PowerDiagGraph links failed checks to possible physical causes and constrains repair routes. An LLM prioritizes these routes, while a deterministic compiler translates selected repairs into authorized field-level edits. Candidates are validated on isolated design copies and committed only after all required engineering checks pass; failed validation can guide replanning. On our constructed 96-task flyback repair benchmark, comprising injected single faults, coupled faults, and held-out natural failures from our design generator, PowerFix achieves 78.7% verified repair success rate (VRSR), compared with 30.1% for the strongest of three LLM baselines. Three additional replanning rounds increase VRSR to 88.4%. These offline results provide pilot-stage evidence within a simulation-based design workflow, with hardware prototype validation and transfer to a second converter topology as the next steps toward deployment.
