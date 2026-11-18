---
title: "Does a Code-Tuned Embedding Model Pay Off? papr-embed-code-1 in Qdrant"
source: "Qdrant"
category: "综合"
score: 78
published: "2026-11-18T08:00:00+08:00"
link: "https://qdrant.tech/blog/papr-embed-code/"
tags: ["papr-embed", "代码检索", "CoIR"]
---

# Does a Code-Tuned Embedding Model Pay Off? papr-embed-code-1 in Qdrant

Qdrant 分析代码专用嵌入模型 papr-embed-code-1，指出其训练数据与 CoIR 重叠带来的评测争议。

[阅读原文](https://qdrant.tech/blog/papr-embed-code/)

## 内容

If you search code, you’ve probably asked this: is a code-specific embedding model worth it, or is a strong general one good enough?

Papr’s [papr-embed-code-1](https://paprai.substack.com/p/introducing-papr-embed-schema-native) is a good test case. It’s [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-4B) trained further on code retrieval, with open weights in two sizes: [0.6B](https://huggingface.co/papr-ai/papr-embed-code-1-0.6b) and [4B](https://huggingface.co/papr-ai/papr-embed-code-1-4b). Papr reports top scores on CoIR, a code retrieval benchmark. But it trained on most of CoIR’s training data, and its model card says so. Papr also [reports the 4B at #1](https://paprai.substack.com/p/introducing-papr-embed-schema-native) on MTEB’s two held-out code leaderboards, RTEB (Code) and CodeRAG.
