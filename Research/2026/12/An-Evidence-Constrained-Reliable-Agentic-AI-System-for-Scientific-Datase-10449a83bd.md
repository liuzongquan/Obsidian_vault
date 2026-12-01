---
title: "An Evidence-Constrained Reliable Agentic AI System for Scientific Dataset Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38498"
tags: ["CREST", "证据约束", "科学数据分析"]
---

# An Evidence-Constrained Reliable Agentic AI System for Scientific Dataset Analysis

提出CREST证据约束Agent系统，构建实验证据图以提升科学数据集分析可靠性，覆盖千万数据集。

[阅读原文](https://arxiv.org/abs/2611.38498)

## 内容

arXiv:2611.38498v1 Announce Type: new
Abstract: The fast-evolving field of Artificial Intelligence for Science (AI4S) has shown the critical role of scientific data in driving breakthroughs. This trend has led to various data-sharing services. As these platforms accumulate datasets, their role is moving beyond hosting and distribution. Researchers need platform-level analysis services to inspect files, understand basic file structure, and compute statistics. Existing data-sharing services and data-asking LLM agents usually treat files as flat inputs, making it hard to identify experimental-supported evidence, and thus produce unreliable results. This paper introduces CREST, an evidence-constrained agentic AI system for scientific dataset analysis. CREST builds an experiment-organized evidence graph that captures file roles and relationships, and then selects query-specific evidence. A role-aware analytical executor derives the evidence execution constraints for reliable analytical steps. CREST is deployed online, covering 10 million real-world datasets and 1 PB of source files. Offline and online evaluations show that CREST improves answer accuracy, evidence grounding, and hallucination control with production-level effectiveness.
