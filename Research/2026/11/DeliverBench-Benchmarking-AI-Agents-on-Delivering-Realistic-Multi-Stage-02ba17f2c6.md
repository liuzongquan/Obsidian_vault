---
title: "DeliverBench: Benchmarking AI Agents on Delivering Realistic Multi-Stage Professional Projects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03412"
tags: ["DeliverBench", "Agent评测", "项目交付"]
---

# DeliverBench: Benchmarking AI Agents on Delivering Realistic Multi-Stage Professional Projects

DeliverBench以11个多阶段专业项目和150个子任务评测智能体，最强系统最终交付仅65分。

[阅读原文](https://arxiv.org/abs/2611.03412)

## 内容

arXiv:2611.03412v3 Announce Type: replace
Abstract: LLM agents are judged by what they deliver, and in professional work what gets delivered is a project, not a task. A project pays off only if the whole package holds together, and one weak part can limit the value of the rest. Yet existing benchmarks mostly test agents on one task at a time, leaving a gap between the capability we measure and the outcome that makes agents useful. To address this gap, we introduce DeliverBench, which tests whether agents can carry a project from brief to final delivery. Reconstructed from real materials with 13 domain experts, its 11 projects span settings such as financial due diligence, legal contract drafting, and drug safety reporting. They comprise 150 subtasks, with 2-15 subsequent releases of new materials and client feedback per project. Later subtasks build on the agent's own earlier deliverables, so unresolved errors can carry into downstream work. Expert rubrics assess each subtask submission and the final delivery package. Across seven model-harness systems, the best scores 65.0/100 on final delivery and passes 50.0% of subtasks at a 90-point threshold. Together, these results suggest that task-level capability does not simply compose into delivery; delivery also depends on keeping the work coherent as it evolves.
