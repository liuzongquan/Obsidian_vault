---
title: "When Does Label-Free Deconfounding of Document Embeddings Work?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19350"
tags: ["文档嵌入", "去混杂", "无标签"]
---

# When Does Label-Free Deconfounding of Document Embeddings Work?

论文系统研究文档嵌入的无标签去混杂，发现简单几何方法可恢复部分监督收益，但代理对齐和干预覆盖影响效果。

[阅读原文](https://arxiv.org/abs/2611.19350)

## 内容

arXiv:2611.19350v1 Announce Type: new
Abstract: Document embeddings encode spurious attributes that can distort semantic comparisons; yet supervised erasure requires metadata that is often unavailable. We systematically investigate label-free deconfounding across corpora and embedding models. Our results show that label-free methods improve semantic utility over unprocessed embeddings, while simple geometric approaches recover much of the supervised benefit, sometimes matching metadata-supervised erasure in linear confounder recoverability and semantic utility. We identify two distinct causes of ineffective erasure: poor proxy-confounder alignment and insufficient intervention coverage. Crucially, confounder recoverability and semantic utility are distinct dimensions of deconfounding success: utility can improve despite residual confounder information, while stronger suppression does not necessarily improve utility. Moreover, reduced linear recoverability can coexist with substantial nonlinear recoverability. Together, these findings distinguish confounder discovery from intervention effectiveness and highlight the importance of evaluating nuisance suppression alongside semantic preservation.
