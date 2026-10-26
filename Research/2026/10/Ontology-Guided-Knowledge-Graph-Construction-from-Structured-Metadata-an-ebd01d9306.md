---
title: "Ontology-Guided Knowledge Graph Construction from Structured Metadata and Climate Science Publications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32725"
tags: ["知识图谱", "气候科学", "Gemini-2.5-flash"]
---

# Ontology-Guided Knowledge Graph Construction from Structured Metadata and Climate Science Publications

用多智能体本体引导框架从2000篇气候论文构建知识图谱，Gemini-2.5-flash与人工标注一致性0.64-0.70。

[阅读原文](https://arxiv.org/abs/2610.32725)

## 内容

arXiv:2610.32725v1 Announce Type: cross
Abstract: The rapid expansion of scientific literature far outpaces the speed of manual curation, creating a fundamental bottleneck in extracting structured knowledge from scientific texts. To address this, we introduce an agentic, ontology-guided framework for knowledge graph (KG) construction. Our framework utilizes specialized agents for document understanding, information extraction, ontology conformance, and entity linking. First, an LLM extracts factual knowledge in the form of triples with explicit textual evidence from research papers. Then the triplets undergo a multistage verification process to ground the triplets in the ontology. By enforcing schema constraints and requiring evidence in the form of text fragments, we ensure the data is both semantically consistent and traceable. In an agreement study over 1,000 extracted triplets, Gemini-2.5-flash achieves Cohen's $\kappa$ scores of 0.640--0.700 against three human annotators, matching the human--human agreement range of 0.616--0.689. We applied this framework to 2,000 scientific publications and construct a novel, ontology-grounded KG for climate science with 133,990 nodes and 755,308 relations; of the 23,327 triplets that the publications contribute after validation, 98.96\% are judged correct. The pipeline code and KG is publicly available https://github.com/aayushacharya/climatekg.
