---
title: "When Does Depth Matter For In-Context Learning? Adaptive Inference in Deep Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16694"
tags: ["ICL理论", "深度", "function vectors"]
---

# When Does Depth Matter For In-Context Learning? Adaptive Inference in Deep Transformers

给出线性注意力Transformer深度与分布式推理理论，解释前馈块与多层的自适应推断优势。

[阅读原文](https://arxiv.org/abs/2606.16694)

## 内容

arXiv:2606.16694v3 Announce Type: replace-cross
Abstract: Transformers perform computations through many successive attention and feedforward blocks, allowing them to learn complex correlations between a large collection of coupled variables. When does stacking successive attention-feedforward computations over many layers provide a computational advantage over a single transformer block? We address this question by examining in-context learning in generalized linear attention transformers. We first introduce a general theory of distributed inference in such transformers, subject to constraints on communication and depth. We show that such systems can exploit internal representations (`function vectors') to infer a latent context variable at increasingly finer scales over its layers. For an in-context linear regression task, the theory predicts that while one-layer transformers without feedforward blocks are optimal for Gaussian priors over the context variable, multi-layer transformers are superior for non-Gaussian, tree-like priors. Trained linear attention transformers reproduce quantitative predictions from the theory. Using causal key-patching experiments, we verify that function vectors in intermediate layers mediate adaptive routing of information. Our results suggest that depth and feedforward blocks enable transformers to implement adaptive inference, and this is advantageous when the distribution over latent variables has hierarchical structure.
