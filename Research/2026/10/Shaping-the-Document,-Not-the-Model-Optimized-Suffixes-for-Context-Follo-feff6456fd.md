---
title: "Shaping the Document, Not the Model: Optimized Suffixes for Context Following"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26236"
tags: ["文档后缀", "上下文遵循", "离散搜索"]
---

# Shaping the Document, Not the Model: Optimized Suffixes for Context Following

通过离散token搜索优化文档后缀，使模型遵循文档内容而非参数知识，效果接近激活引导。

[阅读原文](https://arxiv.org/abs/2610.26236)

## 内容

arXiv:2610.26236v1 Announce Type: new
Abstract: When a user supplies a document and wants the answer drawn from it, a language model is expected to follow it even when it contradicts its parametric knowledge. Prior work has focused on making the model rely on context by steering activations, contrasting logits during decoding, or instructing it in plain language. We ask whether the document alone, with no instruction written into it and no access to the model at inference time, is enough. We optimize a document suffix by discrete token search, starting from the answer to a single question and extending the objective to a set of passages, to multi-hop questions that follow from the planted fact, and to later turns of a conversation. On counterfactual passages that contradict parametric knowledge of the model, the suffix flips nearly all items the model resists across three instruction-tuned model families, in most settings outperforms the decoding baseline and the strongest instruction we could write, and matches activation steering. Controls show that the suffix largely acts through the passage rather than injecting the answer, and a single suffix per model transfers to unseen passages. Each extended objective carries the effect to its target, so the objective, not only the document, sets how far the effect reaches.
