---
title: "When Code Works but the License Doesn't: Evaluating License Constraint Handling in Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23299"
tags: ["许可证约束", "编码智能体", "合规"]
---

# When Code Works but the License Doesn't: Evaluating License Constraint Handling in Coding Agents

实验评估编码智能体在专有软件开发中识别与保持软件许可证约束的能力，发现功能与合规存在差距。

[阅读原文](https://arxiv.org/abs/2611.23299)

## 内容

arXiv:2611.23299v1 Announce Type: cross
Abstract: Coding agents increasingly undertake repository-level development, including dependency selection, source modification, and software deployment. However, existing evaluations prioritize functional success over licensing correctness and commercial suitability.
We investigate whether agents recognize and preserve software-license constraints when developing proprietary software. Experiments across multiple agents examine permissive and copyleft licenses, missing licensing information, transitive dependencies, source modification, dual licensing, vendoring, and distribution contexts. Agent traces, repository changes, and final artifacts are evaluated against licensing ground truth.
Results reveal a persistent gap between functional and licensing correctness. Agents can successfully build and test software while overlooking licensing constraints involving provenance, authorization, and distribution. Better outcomes emerge when licensing information translates into engineering actions such as dependency substitution, architectural changes, and release gating. We argue that licensing in agentic development requires contextual constraint recognition and preservation across the software lifecycle, not merely license classification.
