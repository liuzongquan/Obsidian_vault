---
title: "Large Language Model Agents for Evidence Based Genetic Disease Severity Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.19569"
tags: ["ReAct", "遗传病分级", "RAG"]
---

# Large Language Model Agents for Evidence Based Genetic Disease Severity Classification

构建ReAct+RAG智能体对10211个HPO表型分级，表型级准确率93.55%，外部验证一致率95.2%。

[阅读原文](https://arxiv.org/abs/2609.19569)

## 内容

arXiv:2609.19569v3 Announce Type: replace-cross
Abstract: Disease severity classification for genetic conditions is subjective and labor-intensive, creating bottlenecks in genomic screening, where commercial panels vary widely in size and overlap. We developed an autonomous AI agent integrating Reasoning and Acting (ReAct) with Retrieval-Augmented Generation (RAG) to classify 10,211 Human Phenotype Ontology terms. It uses American College of Medical Genetics (ACMG)-endorsed severity guidelines and American College of Obstetricians and Gynecologists (ACOG) quality-of-life criteria to retrieve PubMed literature, generate interpretable reasoning chains, and independently verify claims. At the phenotype level, using expert-curated cohorts, the agent achieved 93.55% accuracy (MCC 0.9237) with 82.6% to 91.4% of claims supported by direct evidence or valid inferences. Gene-level severity was aggregated across 8,738 pairs, identifying 3,283 autosomal recessive pairs with severe or profound presentations. External validation showed 95.2% concordance with Mackenzie's Mission gene list. This system enables standardized panel design by providing reliable, automated classification supported by direct evidence.
