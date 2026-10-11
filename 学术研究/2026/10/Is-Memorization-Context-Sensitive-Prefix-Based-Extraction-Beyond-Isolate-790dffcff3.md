---
title: "Is Memorization Context-Sensitive? Prefix-Based Extraction Beyond Isolated Prefixes"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 77
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12085"
tags: ["记忆提取", "RAG", "前缀抽取"]
---

# Is Memorization Context-Sensitive? Prefix-Based Extraction Beyond Isolated Prefixes

研究上下文对LLM记忆提取的影响，发现存在上下文鲁棒的核心样本与受上下文影响的边界样本。

[阅读原文](https://arxiv.org/abs/2610.12085)

## 内容

arXiv:2610.12085v1 Announce Type: new
Abstract: Large language models (LLMs) can expose memorized training sequences under prefix-based extraction: given a prefix from a training example, the model may assign high probability to the original continuation. In deployed systems, however, prefixes are rarely evaluated in isolation. They often appear together with instructions, retrieved documents, or other task-specific context, as in retrieval-augmented generation (RAG). This motivates examining whether contextual conditioning mitigates memorization or merely changes the set of memorized samples that become extractable. We investigate this issue through paired item-level measurements of probabilistic suffix extraction. For each prefix-suffix pair, we score the target suffix under an empty prompt and under retrieved contexts of varying relevance, across three open-weight instruction-tuned models. We find that context does not simply erase memorization. Instead, extractable memorization consists of a context-robust core and a context-sensitive boundary. Many samples that are extractable without context remain extractable under the retrieved context, especially as the prefix length increases. At the same time, context mainly affects marginal samples near the extraction threshold: it suppresses some exposures, but also enables new ones that are missed by prefix-only evaluation. These findings qualify the view that RAG reduces memorization risk. Context can lower aggregate extraction by suppressing boundary cases, yet robustly extractable samples persist, and context-enabled extractability remains security-relevant.
