---
title: "Symb-xMIL: Symbolic Explanations for Multiple Instance Learning in Digital Pathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.06224"
tags: ["Symb-xMIL", "符号解释", "病理MIL"]
---

# Symb-xMIL: Symbolic Explanations for Multiple Instance Learning in Digital Pathology

提出符号化可解释MIL框架Symb-xMIL，量化模型行为与逻辑规则的对齐程度。

[阅读原文](https://arxiv.org/abs/2606.06224)

## 内容

arXiv:2606.06224v3 Announce Type: replace
Abstract: Explanations of multiple instance learning (MIL) models are widely used for validation and discovery in digital histopathology. Existing methods primarily rely on heatmaps that highlight influential regions but do not explain how evidence from different tissue regions is combined to produce a prediction. This limits interpretability, especially when decisions depend on interactions between tissue features. We introduce Symbolic explainable MIL (Symb-xMIL), a post-hoc explanation framework that quantifies how a MIL model's behavior aligns with human-readable decision rules, expressed as logical relationships (e.g., AND, OR, NOT) between input features. These alignment scores reveal semantic patterns underlying the model's predictions. We evaluate Symb-xMIL on synthetic and real-world histopathology datasets. On synthetic MIL data, Symb-xMIL reliably recovers ground-truth logical rules. In a clinical tumor detection task, the best-aligned rules uncover heterogeneous decision patterns and expose hidden model errors. On an HPV-prediction task on TCGA-HNSCC, a cohort of head and neck cancer, our framework refines patient survival stratification beyond HPV status with potential clinical relevance. Overall, Symb-xMIL extends MIL explainability beyond visual attribution toward structured, rule-based reasoning, enabling more transparent and semantically grounded interpretation of model predictions. Code is available at https://github.com/bifold-pathomics/Symb-xMIL.
