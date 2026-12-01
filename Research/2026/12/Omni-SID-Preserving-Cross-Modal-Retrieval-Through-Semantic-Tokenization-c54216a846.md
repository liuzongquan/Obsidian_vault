---
title: "Omni-SID: Preserving Cross-Modal Retrieval Through Semantic Tokenization for Generative Recommendation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40810"
tags: ["Omni-SID", "语义标识符", "跨模态检索"]
---

# Omni-SID: Preserving Cross-Modal Retrieval Through Semantic Tokenization for Generative Recommendation

提出Omni-SID语义分词器，联合优化重建与近边界检索排序，用于跨模态检索和生成推荐。

[阅读原文](https://arxiv.org/abs/2611.40810)

## 内容

arXiv:2611.40810v1 Announce Type: new
Abstract: Continuous multimodal embeddings and discrete semantic identifiers (SIDs) address complementary objectives: the former aligns heterogeneous observations in a metric space, whereas the latter allocates a finite catalog code budget for generative indexing and decoding. Standard residual vector quantization minimizes global reconstruction distortion, which can invert near-boundary query-candidate comparisons and force spurious fine-grained agreement when discriminative modalities are absent. We introduce Omni-SID, a retrieval-preserving semantic tokenizer learned over a frozen omni-modal embedding provider. Omni-SID jointly optimizes reconstruction commitment, query-margin preservation over near-boundary candidate triples, and partial-view coarse-prefix agreement gated by detached shared-evidence confidence. By coupling near-boundary comparisons with paired observation subsets during training, the tokenizer separates evidence-supported cross-view invariance from semantic shifts caused by missing audio, video, image, or text streams. We derive a deterministic pairwise margin certificate characterizing when continuous top-K rankings survive quantization, and export a versioned catalog manifest that serves dense retrieval, autoregressive decoding, parallel masked generation, discriminative ranking, and slate scoring from a single discrete code assignment. Across cross-modal audio-video retrieval and multimodal recommendation benchmarks, our evaluation framework isolates tokenizer retention and multi-consumer transfer from upstream representation gains under matched code budgets.
