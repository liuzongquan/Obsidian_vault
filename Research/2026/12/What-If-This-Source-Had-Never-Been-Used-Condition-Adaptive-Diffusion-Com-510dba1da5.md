---
title: "What If This Source Had Never Been Used? Condition-Adaptive Diffusion Composition with Exact Source Counterfactuals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40604"
tags: ["数据溯源", "反事实扩散", "训练数据归因"]
---

# What If This Source Had Never Been Used? Condition-Adaptive Diffusion Composition with Exact Source Counterfactuals

构建可精确移除数据源的扩散组合模型，无需重训即可给出精确来源反事实生成。

[阅读原文](https://arxiv.org/abs/2611.40604)

## 内容

arXiv:2611.40604v1 Announce Type: cross
Abstract: How would generated images differ if a source of training data, such as an artist's portfolio, had never been used? Rebuilding the model without that source answers this exactly but requires expensive retraining for each set of removed sources, while training data attribution methods only approximate the answer. We instead build diffusion models that answer this question exactly without retraining. Such a model consists of a shared base model and one component per source, built from its data alone, and removes sources by recombining the remaining components; we call this removal counterfactually exact if it yields exactly the generations of the model rebuilt without them. Equal weights of the components keep exactness but ignore the conditioning input, which harms generation quality, whereas a selector trained on all sources breaks it. We therefore let each source score from its own component how relevant the input is, and let a rule fixed in advance turn the scores into the weights and the merge of the components. We show that recombination stays exact whenever the data of each source affect only its own component and the weights and the merge depend only on the conditioning input, the generation state, and the components. Experiments in text-to-image generation and inpainting show that the models use the sources that each input needs more often than prior compositions that stay exact, and that removing a source changes mainly the generations that relied on it. Exact counterfactuals thus let us measure how each generation depends on each source, and the composition lets us adjust this dependence.
