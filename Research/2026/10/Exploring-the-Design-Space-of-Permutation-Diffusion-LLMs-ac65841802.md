---
title: "Exploring the Design Space of Permutation Diffusion LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20635"
tags: ["排列扩散", "扩散LLM", "推荐重排序"]
---

# Exploring the Design Space of Permutation Diffusion LLMs

比较三种排列扩散LLM参数化方式，在亚马逊三领域推荐重排序任务上评估。

[阅读原文](https://arxiv.org/abs/2610.20635)

## 内容

arXiv:2610.20635v1 Announce Type: cross
Abstract: Permutation generation with language models requires both text-conditioned ranking and a global one-to-one assignment between candidates and output positions. We study this problem through three diffusion-LLM parameterizations: hard-assignment prediction over shuffled candidate-index sequences, soft-assignment prediction over doubly stochastic matrices, and direct ordering-score prediction followed by sorting. The three families place permutation constraints at different stages of prediction and decoding and therefore support different training objectives and sampling procedures. We evaluate these designs on recommendation reranking across three Amazon domains with candidate sets of size 10 and 20. At one function evaluation, the hard- and soft-assignment variants achieve Recall@1 comparable to a constrained masked-diffusion baseline, whereas direct ordering-score prediction guarantees valid permutations without Hungarian assignment or Sinkhorn normalization. Additional function evaluations do not consistently improve ranking quality, and their effect depends strongly on the state representation and training objective. These results show that corruption, prediction parameterization, objective, and decoder should be designed jointly for permutation diffusion with language-model denoisers.
