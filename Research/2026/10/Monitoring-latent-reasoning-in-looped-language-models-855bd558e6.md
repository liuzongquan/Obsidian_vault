---
title: "Monitoring latent reasoning in looped language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18127"
tags: ["循环语言模型", "机制可解释性", "安全"]
---

# Monitoring latent reasoning in looped language models

构建五种视角检查协议分析八个循环语言模型，区分carry循环与re-read循环。

[阅读原文](https://arxiv.org/abs/2610.18127)

## 内容

arXiv:2610.18127v1 Announce Type: new
Abstract: Looped language models (LMs) reuse one block of layers several times per token generation, promising more latent computation at no additional storage cost. Despite their rising popularity, the analysis of looped LMs is still in its infancy: little is known about whether the iterative transformations actually improve their capabilities, or whether these models remain stable under prompt perturbation. We construct an inspection protocol rooted in Mechanistic Interpretability comprising five diverse lenses. We apply it to examine eight looped LMs from four families. Models differ in many aspects but the key one is whether the prompt is transmitted only within the looped state (carry loops: Ouro, LoopUS) or re-supplied at every iteration (re-read loops: Parcae, and Rec-OLMo & Huginn from the Raven family). The results of our study provide valuable insights concerning safety and efficient use of looped language models.
