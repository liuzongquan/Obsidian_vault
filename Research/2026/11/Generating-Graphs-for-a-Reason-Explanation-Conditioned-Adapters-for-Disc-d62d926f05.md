---
title: "Generating Graphs for a Reason: Explanation-Conditioned Adapters for Discrete Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37801"
tags: ["离散流匹配", "图生成", "XAI"]
---

# Generating Graphs for a Reason: Explanation-Conditioned Adapters for Discrete Flow Matching

用自解释GNN的解释作条件，通过适配器与Feynman-Kac引导控制离散流匹配图生成，双条件满足率从4%升至54%。

[阅读原文](https://arxiv.org/abs/2611.37801)

## 内容

arXiv:2611.37801v1 Announce Type: cross
Abstract: Generative models based on discrete flow matching can now efficiently produce molecular graphs for a specified target property. The properties of a graph often result from particular structural motifs within it. However, since different motifs can lead to the same property value, conditioning on the value alone offers no control over which of them a generated graph contains. For predictive models, such motifs can be identified using methods from explainable artificial intelligence (XAI), a field that aims to explain why a model makes a given prediction. In this work, we use the explanations of a self-explaining graph neural network to inform the generation, so that a graph can be requested not only for a target property value but also for the structural concept through which it reaches that value. For this purpose, we propose an adapter-based approach, in which a pretrained discrete flow matching model is kept frozen and receives the property and the concept through separate trainable adapters. New conditions can thereby be added to the same pretrained generator at the cost of training one adapter each. To satisfy both conditions at once, we additionally apply Feynman-Kac steering, which discards unpromising candidates during generation. On a synthetic dataset with known structure-property relationships, the adapters and steering together raise the share of generated graphs that satisfy both conditions from 4% for the unconditional base model to 54%. We believe that our approach extends the role of explanations from interpreting predictive models to controlling generative ones, making it possible to generate graphs that exhibit a target property for a known structural reason.
