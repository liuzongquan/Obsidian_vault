---
title: "Tampered ML: Evaluating LLM Judgment of Machine Learning Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32114"
tags: ["Tampered ML", "研究评审", "实验设计"]
---

# Tampered ML: Evaluating LLM Judgment of Machine Learning Research

构建1858对含方法缺陷的ML实验提案基准，最强模型Opus 5准确率77.9%且受呈现顺序影响。

[阅读原文](https://arxiv.org/abs/2610.32114)

## 内容

arXiv:2610.32114v1 Announce Type: cross
Abstract: One approach to accelerating progress on AI alignment is to automate parts of alignment research itself. Doing so requires systems that can perform reliably on hard-to-supervise research tasks, including identifying flaws in research proposals and evaluating whether a proposed experiment supports its intended claim. To evaluate this capability, we introduce Tampered ML, a benchmark of 1,858 item-pairs, each consisting of an experiment proposal reconstructed from a published machine learning paper and a minimally edited counterfactual that introduces a targeted methodological flaw. Models must identify the more methodologically sound proposal in both presentation orders. A human validation study on a stratified sample estimates that 86% of items are valid (95% CI: 81-91%). Frontier models perform above chance but remain far from reliable (with Opus 5 achieving 77.9% accuracy). They are highly sensitive to the order of presentation and favor flawed designs that appear more specific, transparent, or conventional.
