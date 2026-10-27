---
title: "Advancing SVD-based LLM Compression via Layer-Wise Error Model Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32878"
tags: ["LEMS", "KFAC-SVD", "低秩压缩"]
---

# Advancing SVD-based LLM Compression via Layer-Wise Error Model Search

提出分层误差建模搜索与KFAC-SVD改进低秩压缩，零样本准确率最高提升4.7个百分点，困惑度平均改善19%。

[阅读原文](https://arxiv.org/abs/2610.32878)

## 内容

arXiv:2610.32878v2 Announce Type: new
Abstract: Low-rank SVD-based compression offers a powerful strategy to reduce the computational costs of LLMs. However, existing methods face two key limitations: (i) global rank allocation, where uncalibrated error proxies fail to capture complex error propagation, and (ii) decomposition quality, where Fisher-based estimators suffer from severe rank collapse. In this work, we address these limitations by introducing Layer-wise Error Modeling Search (LEMS) and KFAC-SVD. LEMS advances rank allocation by introducing a layer-wise error surrogate that integrates local and global layer importance alongside a propagation bias, enabling effective global rank allocation via an ILP formulation. KFAC-SVD improves decomposition quality by utilizing token-wise statistics, mitigating the rank deficiency observed in prior Fisher-based SVD approaches. Across Mistral, Qwen3, and Llama 3 model families, we show that LEMS consistently outperforms existing search strategies, delivering significant zero-shot accuracy gains of up to 4.7 p.p. that generalize to model sizes of 70B parameters, while KFAC-SVD achieves an average perplexity improvement of 19%. Project page and code: https://lems-svd.github.io
