---
title: "Decomposing Prompts into Reusable Scaffolds and Task-Specific Residuals"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.14211"
tags: ["提示优化", "可复用脚手架", "DiSR"]
---

# Decomposing Prompts into Reusable Scaffolds and Task-Specific Residuals

提出DiSR将提示分解为可复用教学脚手架与任务残差，跨基准优于单体提示优化。

[阅读原文](https://arxiv.org/abs/2502.14211)

## 内容

arXiv:2502.14211v2 Announce Type: replace
Abstract: Automatic prompt optimization typically treats each prompt as a monolithic text string, requiring task-specific search from scratch and limiting reuse across related tasks. We study a more structured view in which a prompt is decomposed into two components: a reusable Instructional Scaffold that captures shared domain-level instructions, and a concise Task-specific Residual that introduces task-level refinements. Based on this view, we propose DiSR (Discovering instructional Scaffolds and Residuals), a two-stage framework motivated by the intuition that related tasks may share a compact instructional core while differing in a small amount of task-specific information. DiSR first discovers a scaffold from source tasks within a coherent domain and then adapts it to a target task by learning a residual. Across multiple benchmarks, DiSR provides a stronger starting point than manual instructions and monolithic prompt optimization, yielding competitive or improved task performance and often better-calibrated confidence estimates. Additional analyses examine scaffold generalization, residual sparsity, and cross-domain portability, supporting the view that prompt reuse can be studied through scaffold-residual decomposition. Overall, the results suggest a practical and analyzable alternative to optimizing each prompt independently.
