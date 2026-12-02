---
title: "Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15592"
tags: ["Jev", "DecideBench", "读出头"]
---

# Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models

受控比较typed-decision读出，发现backbone规模更关键，27B模型DecideBench达90%。

[阅读原文](https://arxiv.org/abs/2611.15592)

## 内容

arXiv:2611.15592v5 Announce Type: replace
Abstract: In September 2026, TypeSafe announced Jev as the first model in its System One category: unstructured state goes in, and typed, calibrated decisions that software can use directly come out. Jev's architecture and training data are unpublished, but many open typed-decision models have followed, including Nimble, the Decision 1.0-3.0 family and Clef. They answer structured questions about a text (a yes/no check, a choice among labelled options or a graded score) by reading it with a language model and scoring the options with a small readout. Each pairs a different readout with a different backbone, training mix and recipe, so it is unclear which design choices matter. We re-implement five readouts and train all of them under one protocol: the same backbone, the same 15 public English training sources, the same recipe, and the same seed. First, the complexity of the head does not affect accuracy: on Qwen3-0.6B every readout reaches 81.3-82.0% in-domain accuracy, and a 0.5M-parameter cosine head matches the 27M-parameter joint schema head adapted from Clef in-domain at half its inference time. Second, reading all of a text's questions from one prompt matches one prompt per question in accuracy, with 1.6 times faster inference and 2.5 times faster training on one H100, though under causal attention its answers remain sensitive to question order. Third, the backbone's size matters more than either choice: moving from Qwen3-0.6B to Qwen3-4B adds 4 points in-domain and 11 points on held-out sources, while the base, instruct and thinking checkpoints of the same model tie. Embedding and reranking checkpoints bring no gain. A 27B model built on these findings with a larger training mix reaches 90.0% accuracy on DecideBench, 75.7% on the JevBench hard tier, 65.39 on the Decision Index and 81.5 on coherence JevBench. We recommend spending effort on the backbone and keeping the head minimal.
