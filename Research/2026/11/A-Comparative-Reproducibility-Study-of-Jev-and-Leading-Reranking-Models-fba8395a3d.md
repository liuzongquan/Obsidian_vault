---
title: "A Comparative Reproducibility Study of Jev and Leading Reranking Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37664"
tags: ["Jev", "重排序", "28倍加速"]
---

# A Comparative Reproducibility Study of Jev and Leading Reranking Models

Jev重排序模型大规模复现：逐点分级模式效果接近GPT-4o-mini，速度提升28倍、成本降80%。

[阅读原文](https://arxiv.org/abs/2611.37664)

## 内容

arXiv:2611.37664v1 Announce Type: cross
Abstract: Large Language Models achieve state-of-the-art effectiveness in zero-shot document reranking, but their reliance on autoregressive text generation makes them prohibitively slow and expensive for production search environments. Non-generative decision models, which return calibrated probabilities over fixed answer spaces without generating text, offer a promising alternative. In this large-scale reproducibility study, we benchmark Jev, a novel decision model, against established neural rerankers and generative LLMs across 14 diverse datasets spanning web passage search (TREC DL), domain-specific retrieval (BEIR), and reasoning-intensive retrieval (BRIGHT). We reproduce established relevance evaluation paradigms (pointwise binary, pointwise graded, and list-based selection) and map them to Jev's typed primitives. We find that Jev's pointwise graded mode (Score) achieves effectiveness comparable to GPT-4o-mini while delivering up to a 28$\times$ speedup and an 80% cost reduction. Conversely, we demonstrate that list-based selection (Choice) fails catastrophically on datasets with long-tail passage distributions for both Jev and generative models, exposing fundamental vulnerabilities in listwise paradigms over long contexts. We release all code, prompts, and run files to support future reproducibility at https://github.com/alirezamirrokni/JevRerank.
