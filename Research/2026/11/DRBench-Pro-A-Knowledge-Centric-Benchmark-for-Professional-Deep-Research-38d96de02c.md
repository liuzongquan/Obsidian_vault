---
title: "DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34852"
tags: ["DRBench", "深度研究智能体", "知识覆盖"]
---

# DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents

论文发布DRBench Pro，用知识树与关系rubric评测深度研究智能体的覆盖广度与深度，最佳智能体57.04%。

[阅读原文](https://arxiv.org/abs/2611.34852)

## 内容

arXiv:2611.34852v1 Announce Type: cross
Abstract: Deep research agents gather information from multiple sources and synthesize it into reports on complex, open-ended questions. Existing benchmarks assess report quality along several dimensions, but lack a dedicated knowledge-centric evaluation of which research directions a report covers and how deeply it explores them. We introduce DRBench Pro, a benchmark that makes structured knowledge coverage the primary evaluation target. Our automated pipeline builds local knowledge trees from Wikipedia and uses sampled subgraphs to generate research queries and evidence-grounded rubrics. Each rubric corresponds to a relation in the tree, preserving the structure of the knowledge being evaluated. Agents receive only the research query. This structure allows us to measure breadth across major research directions and depth along related knowledge chains, with their geometric mean giving overall coverage. The benchmark includes 144 cases across 24 domains and 44,102 rubrics. Evaluating 16 deep research agents reveals different strengths in breadth and depth, with the best-performing agent reaching 57.04% overall coverage. Rubric judgments agree closely with human annotations, and agent rankings remain stable across the tested metric configurations.
