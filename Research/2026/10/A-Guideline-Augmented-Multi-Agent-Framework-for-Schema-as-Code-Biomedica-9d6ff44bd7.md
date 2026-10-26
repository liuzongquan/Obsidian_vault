---
title: "A Guideline-Augmented Multi-Agent Framework for Schema-as-Code Biomedical Named Entity Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02970"
tags: ["GAMA", "BioNER", "多智能体"]
---

# A Guideline-Augmented Multi-Agent Framework for Schema-as-Code Biomedical Named Entity Recognition

提出GAMA，用指南增强多智能体框架和schema约束提升生物医学NER结构合规性。

[阅读原文](https://arxiv.org/abs/2610.02970)

## 内容

arXiv:2610.02970v3 Announce Type: replace
Abstract: Large language models (LLMs) have shown promising potential for biomedical named entity recognition (BioNER) through instruction following and in-context learning. However, existing LLM-based BioNER methods still face two key limitations. First, retrieved demonstrations and external biomedical knowledge provide limited support for dataset-specific annotation semantics, leaving entity boundaries, type scopes, and annotation conventions ambiguous. Second, free-form generation lacks sufficient structural control, often leading to invalid formats, hallucinated mentions, duplicated entities, and boundary errors. To address these limitations, we propose GAMA, a guideline-augmented multi-agent framework for schema-as-code BioNER. GAMA first induces candidate annotation rules from labeled training instances and verifies them against annotated data to construct reliable dataset-specific guideline memory. Guided by these verified rules, a planning component generates ranked span-type hypotheses with rationales, and a coding component converts them into schema-constrained entity objects. A verification module then checks span grounding, type validity, and structural compliance, and performs dual-loop refinement to correct invalid or low-confidence predictions. Experiments on three widely used BioNER datasets using two different LLMs demonstrate the effectiveness of GAMA, achieving the best performance in four out of six LLM-dataset combinations. Ablation studies further validate the contributions of its key components.
