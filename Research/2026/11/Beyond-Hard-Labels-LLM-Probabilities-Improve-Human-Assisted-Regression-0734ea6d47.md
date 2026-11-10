---
title: "Beyond Hard Labels: LLM Probabilities Improve Human-Assisted Regression"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11111"
tags: ["LLM概率", "软标签", "回归"]
---

# Beyond Hard Labels: LLM Probabilities Improve Human-Assisted Regression

研究保留LLM完整概率向量用于下游回归，发现经人工校正后软标签一致提升回归效率。

[阅读原文](https://arxiv.org/abs/2611.11111)

## 内容

arXiv:2611.11111v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used for text annotation, but their outputs are often reduced to a single categorical label before downstream analysis. This hardening step discards the model's relative support across categories, which may contain useful information when category boundaries are ambiguous. We study whether retaining the full probability vector improves downstream regression when LLM annotations are combined with a limited amount of human annotation. Using matched soft and hard representations from three LLMs across three social-science text datasets, we compare direct regression and human-assisted correction. Soft inputs are not uniformly better when used directly as outcomes, but after human correction, using the probability vector consistently improves regression efficiency across models and datasets. Analyses of repeated human judgments and controlled simulations further show that these gains arise when probability variation beyond the hard category carries useful information about the human-coded outcome. Our results identify output representation as an important design choice in LLM-assisted measurement and support preserving probability outputs for downstream statistical analysis. Code and reproducibility materials are available at https://anonymous.4open.science/r/soft-label-LLM-D201/
