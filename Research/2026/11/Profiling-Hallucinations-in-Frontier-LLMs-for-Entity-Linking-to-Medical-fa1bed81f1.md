---
title: "Profiling Hallucinations in Frontier LLMs for Entity Linking to Medical Ontologies"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18595"
tags: ["幻觉", "SNOMED CT", "临床编码"]
---

# Profiling Hallucinations in Frontier LLMs for Entity Linking to Medical Ontologies

论文分析前沿LLM将临床文本映射到SNOMED CT的幻觉，发现幻觉率仍不适合自主临床编码。

[阅读原文](https://arxiv.org/abs/2611.18595)

## 内容

arXiv:2611.18595v1 Announce Type: new
Abstract: The integration of Large Language Models (LLMs) into healthcare promises to revolutionize clinical documentation and interoperability, yet reliability remains a concern. This study presents a comprehensive analysis of hallucinations by frontier LLMs tasked with mapping clinical text to SNOMED CT. Through rigorous experimentation, we identify a critical reliability gap: LLMs hallucinate medical codes at a rate that currently renders them unsuitable for autonomous clinical coding applications. Paradoxically, constraining models to use ground-truth mention spans exacerbates, rather than mitigates, these hallucinations. We further contribute a taxonomy of hallucination types--including deprecated codes and cross-ontology errors--and demonstrate that general-purpose LLMs significantly underperform compared to specialized zero-shot entity linking approaches. These findings underscore the need for robust verification mechanisms before clinical deployment.
