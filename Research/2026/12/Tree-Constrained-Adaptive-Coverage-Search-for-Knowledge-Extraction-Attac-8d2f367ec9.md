---
title: "Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00801"
tags: ["TCACS", "RAG抽取攻击", "黑盒泄漏"]
---

# Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation

提出面向RAG的黑盒知识抽取框架TCACS，用树约束与自适应覆盖搜索，在27个设置中24个最优，块恢复率最高提升12.07%。

[阅读原文](https://arxiv.org/abs/2612.00801)

## 内容

arXiv:2612.00801v1 Announce Type: new
Abstract: Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extraction attacks (KEAs) to systematically recover sensitive corpus content. Existing KEAs often assume prior knowledge of corpus topics and lack an effective mechanism for balancing broad exploration with focused exploitation, leaving long-tail knowledge poorly covered under limited query budgets. To address these limitations, we propose Tree-Constrained Adaptive Coverage Search (TCACS), a black-box extraction framework that probes a dataset-agnostic taxonomy and uses semantic discrepancies between target and retrieval-free shadow responses to identify corpus-relevant branches. TCACS then performs feedback-aware frontier search, combining structural priors with novelty--redundancy signals to prioritize promising regions and progressively refine saturated nodes. Experiments across three datasets and three commercial RAG backbones show that TCACS achieves the best or tied-best results in 24 of 27 settings, improving the Chunk Recovery Rate by up to 12.07% over the strongest baseline. Its resilience to defenses at different RAG stages further exposes the difficulty of preventing cumulative leakage through natural interactions, highlighting practical privacy risks in deployed RAG systems.
