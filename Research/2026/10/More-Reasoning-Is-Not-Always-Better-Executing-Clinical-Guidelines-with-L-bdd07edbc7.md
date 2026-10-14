---
title: "More Reasoning Is Not Always Better: Executing Clinical Guidelines with LLMs and Rules"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15912"
tags: ["MedDEx", "临床指南", "规则执行"]
---

# More Reasoning Is Not Always Better: Executing Clinical Guidelines with LLMs and Rules

提出MedDEx结构化患者状态并交由规则执行器执行临床指南，提升准确率并降低推理成本。

[阅读原文](https://arxiv.org/abs/2610.15912)

## 内容

arXiv:2610.15912v1 Announce Type: new
Abstract: Large language models (LLMs) have shown considerable promise in clinical decision support. However, existing approaches often rely on multi-step reasoning or multi-agent collaboration to execute clinical guidelines, introducing substantial computational overhead without reliably preventing decision errors. To address these limitations, we propose a framework for Medical Decision Execution (MedDEx) that integrates structured patient states with deterministic rule execution to support guideline-based treatment planning. MedDEx separates clinical record interpretation from guideline execution, leveraging LLMs to extract patient information and generate treatment plans while assigning guideline-defined decision logic to a rule executor. Experiments across multiple clinical guideline benchmarks demonstrate that MedDEx improves decision accuracy while reducing inference costs. Further analyses highlight the critical roles of structured patient representations and deterministic rule execution, suggesting that additional LLM reasoning does not necessarily translate into better guideline adherence.
