---
title: "Latent Fact Composition under Next-Token Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21921"
tags: ["Baton", "两跳推理", "循环模型"]
---

# Latent Fact Composition under Next-Token Training

提出Baton循环Transformer把中间实体作为token传入第二循环，并分析逐token训练下精度先升后降。

[阅读原文](https://arxiv.org/abs/2611.21921)

## 内容

arXiv:2611.21921v1 Announce Type: new
Abstract: Controlled studies of latent two-hop reasoning train transformers to predict only the answer, whereas language models are trained to predict every token. We ask whether a model trained on every token learns to answer two-hop questions whose intermediate entity appears in no two-hop training example. We build a synthetic corpus with such questions. On this corpus every term of the loss can be computed exactly. A looped transformer, a standard transformer and DiscoLoop answer almost none of these questions. We therefore introduce the Baton family of looped transformers. They pass the intermediate entity to the second loop as a token embedding. When trained to predict only the answer, two of its three variants answer these questions almost perfectly. We then relate the success and failure of each model to three design conditions. Experiments that change one condition at a time agree with this hypothesis. When Baton is trained on every token, however, its accuracy on these questions rises and then declines. We further split the gradient of the next-token loss into three terms. Removing the two terms that depend on the particular training set raises the peak accuracy but does not remove the decline. The decline arises in the second hop while the model still recalls both facts.
