---
title: "The Transformer Revolution, Part 1: Dynamic Processing through Output-Weight Interconnections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03921"
tags: ["Transformer", "SIDPP", "可解释性"]
---

# The Transformer Revolution, Part 1: Dynamic Processing through Output-Weight Interconnections

从机械结构角度重构Transformer推理，提出序列级交互动态并行处理框架解释提示敏感性。

[阅读原文](https://arxiv.org/abs/2608.03921)

## 内容

arXiv:2608.03921v5 Announce Type: replace
Abstract: We reinterpret Transformer inference through a functionally equivalent mechanical-structural reconstruction of its architecture. Parameterized transformations of token representations are represented by simple neural networks linked through output-input and output-weight interconnections. During inference, outputs generated from the current input determine other networks' weights and transformations, giving rise to Sequence-level Interactive Dynamic Parallel Processing (SIDPP). Whereas the functional description specifies attention through scores and weighted aggregation of values, the reconstruction reveals its causal mechanism: two successive types of inter-token interactions implemented by interwoven output-weight interconnections. Comparing masking-based and blank-extended autoregressive attention, we also show that distinct functional organizations and mechanical-structural realizations yield the same input-output function. For a fixed Transformer architecture, dynamic parameters generated during inference grow linearly with prompt length, at an architecture-dependent rate, whereas static parameters remain constant. We call this structural dependence strong prompt sensitivity. GPT-4.5's recent Turing test results illustrate a puzzling prompt-dependent behavioral phenomenon for which the framework offers a viable explanatory route, without constituting empirical validation. We discuss implications for interpretability, control, predictability, and neuromorphic construction. Finally, known biological mechanisms support the in-principle neural constructibility of a form of SIDPP, motivating Conjecture T as a conditional hypothesis concerning cortical language processing.
