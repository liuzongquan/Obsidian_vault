---
title: "BIRD-Persona: A Persona-Aware Benchmark for SQL and pandas Analytics Code Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28542"
tags: ["BIRD-Persona", "SQL与pandas", "代码生成基准"]
---

# BIRD-Persona: A Persona-Aware Benchmark for SQL and pandas Analytics Code Generation

发布人格分层的SQL与pandas分析代码基准，九模型中八个SQL表现优于pandas。

[阅读原文](https://arxiv.org/abs/2611.28542)

## 内容

arXiv:2611.28542v1 Announce Type: new
Abstract: Production text-to-code systems use large language models to turn natural-language analytics requests into executable SQL and pandas code. Existing benchmarks cover both tasks but do not isolate when performance diverges between them. We introduce BIRD-Persona, a persona-stratified extension of BIRD-Python that adds novice and expert rewrites to tasks with matched SQL and pandas ground truth, along with schema variants and task-structure annotations. Across 1,534 tasks, nine models, and 245,592 evaluations, SQL outperforms pandas for eight of nine systems. The gap varies by condition: expert, schema-explicit prompts improve both paradigms but help SQL more; schema representations have mixed, model-dependent effects; and selected-column burden widens the gap while subqueries do not. By making user phrasing a controlled benchmark dimension, BIRD-Persona supports persona-aware and paradigm-aware evaluation of natural-language analytics systems. The dataset is available at https://huggingface.co/datasets/optum-cognition-lab/BIRD-Persona.
