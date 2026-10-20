---
title: "Trust Before Fusion: QIMG-7 and Source-Aware Resolution for Polluted Multimodal RAG"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.10798"
tags: ["QIMG-7", "多模态RAG", "来源可信度"]
---

# Trust Before Fusion: QIMG-7 and Source-Aware Resolution for Polluted Multimodal RAG

发布QIMG-7多模态检索污染基准，提出免训练来源感知信任解析，最佳平衡分0.816。

[阅读原文](https://arxiv.org/abs/2607.10798)

## 内容

arXiv:2607.10798v2 Announce Type: replace
Abstract: Multimodal retrieval-augmented generation (RAG) is often evaluated with clean evidence, yet real retrieval can return topically relevant but unreliable content: false text and misleading images from corrupted metadata, entity swaps, typographic overlays, semantic edits, adversarial patches, blends, or style transfer. We introduce QIMG-7, a controlled benchmark for multimodal retrieval pollution in multi-sentence factual QA, spanning four datasets, seven image-attack families, and 16 paired clean/polluted regimes, for 1,760 evaluation rows per method. Across four generator/gate stacks, naive multimodal fusion is brittle: in the main gpt-4o-mini stack, Full-MM support drops from 0.908 with clean text to 0.490 with polluted text, often making Parametric fallback safer than retrieval. We propose source-aware trust resolution (SATR), a training-free approach that compares Parametric, Text-only, and Full-MM candidate answers and selects among candidate answers or falls back based on source reliability. The Field-Selector variant achieves the best balanced score, 0.816, improving over Full-MM by 11.7 points and over the Cascaded Router by 2.7 points. Ablations show that, in this text-first setting, explicit text-reliability modeling is the dominant driver of these gains. Overall, in text-first factual QA with multimodal retrieval conflict, our results support selective trust rather than unconditional fusion. Artifacts are available at https://github.com/SaadElDine/Trust\_Before\_Fusion.
