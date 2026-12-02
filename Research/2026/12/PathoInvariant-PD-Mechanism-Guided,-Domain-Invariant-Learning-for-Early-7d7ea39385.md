---
title: "PathoInvariant-PD: Mechanism-Guided, Domain-Invariant Learning for Early Parkinson's Disease Detection from Blood Transcriptomes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00417"
tags: ["PathoInvariant-PD", "帕金森", "域不变"]
---

# PathoInvariant-PD: Mechanism-Guided, Domain-Invariant Learning for Early Parkinson's Disease Detection from Blood Transcriptomes

提出PathoInvariant-PD，用通路约束与域不变学习提升帕金森血转录组泛化。

[阅读原文](https://arxiv.org/abs/2612.00417)

## 内容

arXiv:2612.00417v1 Announce Type: cross
Abstract: Blood gene-expression signatures of Parkinson's disease (PD) rarely reproduce across laboratories: effects are small, batches are diagnosis-unbalanced, whole blood is a cell mixture, and gene lists are unstable. We propose PathoInvariant-PD, a biologically constrained, domain-invariant neural network whose hidden layer is restricted to Reactome pathways (64,572 weights instead of $1.2\times10^7$), with a gradient-reversal domain discriminator removing batch and site information, a cross-cohort consistency loss, a graph-smoothed pathway read-out, and Monte-Carlo-dropout ensembles for uncertainty. We re-process the 558 raw CEL files of GSE99039 (205 idiopathic PD, 233 controls, 37 batches) and harmonise two older-array cohorts (GSE72267, GSE6613). On the authors' partition PathoInvariant-PD reaches AUC 0.78, reproducing published results, but this regime is partly batch-driven: within-batch centring sends every baseline to chance. Holding out whole batches or sites, all methods fall to AUC of about 0.6 (PathoInvariant-PD 0.60; linear SVM 0.65). Externally, however, only PathoInvariant-PD does not degrade (AUC 0.68 and 0.69 vs. 0.57 for the SVM on GSE6613). Neuroinflammation/immune pathways dominate its predictions. Ablations attribute transfer to the structured encoder-head pair, while invariance terms are neutral at these batch sizes. Blood-cell composition scores alone reach AUC 0.63, and the signature is shared with other neurodegenerative diseases.
