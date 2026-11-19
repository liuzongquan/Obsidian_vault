---
title: "VETO: Towards Protecting Images From Frontier AI Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27292"
tags: ["VETO", "图像防护", "VetoBench"]
---

# VETO: Towards Protecting Images From Frontier AI Editing

提出白盒图像隐形防护VETO，抑制前沿编辑器对图像内容的提取式改写。

[阅读原文](https://arxiv.org/abs/2607.27292)

## 内容

arXiv:2607.27292v2 Announce Type: replace
Abstract: Modern image editors blur the boundary between image editing and text-to-image synthesis, extracting people and objects from a single photo and inserting them into new scenes without subject-specific fine-tuning. Existing defenses struggle to disrupt such manipulations in these models without large, visibly damaging perturbations to the images. We introduce VETO, a white-box image-cloaking method for open-weight editors that maximizes the entropy of attention between reference image and generation tokens to disrupt selective retrieval of source details, while requiring neither the future editing instruction nor modifications to the model. We also introduce VetoBench, a benchmark of 300 benign and harmful tasks balanced between within-scene editing and recontextualization. Full Pareto evaluations on FLUX.2 and FIBO-Edit across three benchmarks and five perturbation budgets demonstrate overall better protection-fidelity trade-offs, particularly against recontextualization. Protected images remain effective on fine-tuned and distilled variants of the editor without reoptimization.
