---
title: "CatalyticMLLM: A Graph-Text Multimodal Large Language Model for Catalytic Materials"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17254"
tags: ["CatalyticMLLM", "催化材料", "图文本多模态"]
---

# CatalyticMLLM: A Graph-Text Multimodal Large Language Model for Catalytic Materials

提出CatalyticMLLM，统一催化材料性质预测与逆向设计，构建闭环筛选流程。

[阅读原文](https://arxiv.org/abs/2605.17254)

## 内容

arXiv:2605.17254v5 Announce Type: replace
Abstract: Property prediction and inverse structural design of catalytic materials are typically modeled as two independent tasks: the former predicts target properties from given structures, whereas the latter generates candidate structures conditioned on desired properties. Although this decoupled paradigm facilitates the construction of a ``generation--evaluation--screening'' workflow, the two models may have different domains of applicability because they are trained on different data distributions. Consequently, during closed-loop optimization, the generative model may produce structures that fall outside the reliable applicability domain of the evaluation model, while prediction errors from the evaluator may accumulate over successive iterations, ultimately degrading inverse-design performance.
In this work, we propose CatalyticMLLM, a unified graph--text multimodal large language model for catalytic materials that integrates \textbf{property prediction} and \textbf{inverse design} within a single model and a shared representation space. Under this unified framework, CatalyticMLLM not only performs reliable property prediction by jointly leveraging three-dimensional structures and textual information, but also generates and screens physically feasible CIF candidates conditioned on target properties, thereby establishing a closed-loop workflow of ``inverse design--prediction--screening--redesign.'' Experimental results demonstrate that the unified paradigm outperforms decoupled baselines in both catalytic relaxation-energy prediction and inverse-design tasks, validating the effectiveness of jointly modeling property prediction and structure generation within a single multimodal model.
