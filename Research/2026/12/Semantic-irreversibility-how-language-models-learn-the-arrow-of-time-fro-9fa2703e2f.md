---
title: "Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05007"
tags: ["语义不可逆性", "时间箭头", "幂律缩放"]
---

# Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning

提出语义不可逆性指标，发现其跨语料呈幂律缩放，预训练中模型逐步掌握更长文本跨度，后训练中与推理能力正相关。

[阅读原文](https://arxiv.org/abs/2612.05007)

## 内容

arXiv:2612.05007v1 Announce Type: cross
Abstract: Natural language has an arrow of time at every scale, from the ordering of words to the causal progression of ideas. How large language models (LLMs) acquire this directionality during training remains poorly understood. Here we introduce semantic irreversibility, a measure of how strongly a language model favors a text in its original order over one whose intact chunks are arranged in reverse. We find that semantic irreversibility exhibits universal power-law scaling across corpora, decreasing as the size of the preserved chunks increases. During pre-training, language models progressively acquire coherence over larger text spans, suggesting a learning trajectory from local syntax to global discourse structure. During post-training, semantic irreversibility increases with reasoning capability and aligns more closely with task performance than next-token prediction loss does. Together, these findings establish semantic irreversibility as a scale-resolved probe of LLM learning that links the acquisition of linguistic order to the development of reasoning capabilities.
