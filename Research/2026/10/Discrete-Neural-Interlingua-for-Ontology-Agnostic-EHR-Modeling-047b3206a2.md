---
title: "Discrete Neural Interlingua for Ontology-Agnostic EHR Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27047"
tags: ["MEDIATOR", "EHR", "分词器"]
---

# Discrete Neural Interlingua for Ontology-Agnostic EHR Modeling

提出本体无关离散分词器MEDIATOR，MIMIC-III 20任务AUPRC提升4.0点，eICU零样本提升8.6点。

[阅读原文](https://arxiv.org/abs/2610.27047)

## 内容

arXiv:2610.27047v1 Announce Type: cross
Abstract: EHR foundation models promise scalable clinical prediction across health systems, yet their deployment is constrained by a tokenization bottleneck. The same clinical concept can appear as different ontology codes, local identifiers, synonyms, or free-text descriptions, which standard EHR tokenizers treat as unrelated symbols. A model trained on MIMIC-III with a closed-vocabulary tokenizer can use only 13% of eICU events. We introduce MEDIATOR, a discrete ontology-agnostic tokenizer that maps any clinical concept expressed as text into a shared vector-quantized codebook, turning EHR harmonization into open-vocabulary tokenization without manual mappings or a fixed vocabulary. Trained with synonym supervision and guided by enriched concept descriptions, code co-occurrence, and relation graphs, MEDIATOR collapses equivalent expressions while organizing distinct concepts in a medically meaningful discrete space. Used as the token interface of an EHR Transformer, MEDIATOR improves mean AUPRC over the strongest prior tokenizer by 4.0 points (8% relative) on 20 MIMIC-III tasks and by 8.6 points (29% relative) in zero-shot transfer to 14 eICU tasks, where it uses all events. The transfer gain combines coverage and representation, as MEDIATOR remains the best tokenizer under identical inputs (+1.0 and +1.9 points on operational and subcohort-mortality tasks). Same-encoder controls show that the text encoder drives in-domain accuracy, while the learned objectives of MEDIATOR drive transfer robustness and entity-linking quality. MEDIATOR also enables transferable attribution across hospitals.
