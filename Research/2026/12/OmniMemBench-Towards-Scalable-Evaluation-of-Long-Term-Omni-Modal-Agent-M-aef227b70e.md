---
title: "OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41580"
tags: ["OmniMemBench", "全模态记忆", "长期记忆"]
---

# OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory

发布OmniMemBench全模态长期记忆基准，含6655个问答，揭示媒体转字幕与检索的权衡。

[阅读原文](https://arxiv.org/abs/2611.41580)

## 内容

arXiv:2611.41580v1 Announce Type: new
Abstract: Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generation errors. We introduce OmniMemBench, a long-term memory benchmark of multi-session dialogues that interleave images, audio, and video, with 103 characters and 6,655 QAs across eight task types and four context tiers. An anti-leakage pipeline filters out questions that a text-only model can answer from the dialogue alone. Two LLM-judged retrieval metrics, Clue Coverage and Entry Relevance, score the retrieved content rather than entry IDs, so RAG and memory systems can be diagnosed on the same scale. Injecting unrelated distractor sessions scales the context from 128K to 1M tokens while keeping the evidence and answers fixed. We evaluate 13 pipeline configurations and seven full-context models with GLM-5.2 as the judge, and validate its answer and retrieval scores against independent human annotations. The strongest full-context models score highest overall, while simple retrieval remains better at single-hop fact lookup. Converting media to captions works better than indexing raw media in all four methods that support both, yet case studies show that captions can drop perceptual details, raw-media retrieval can miss the required entry, and the QA model can misread correctly retrieved media. Retrieving more entries improves QA, whereas a larger model for memory construction brings no consistent gain. OmniMemBench provides a common testbed for studying how multimodal agents retain, retrieve, and use past information. The evaluation code (https://github.com/jshmshijh/OmniMemBench) and benchmark dataset (https://huggingface.co/datasets/jshmsjh/OmniMemBench) are publicly available.
