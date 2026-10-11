---
title: "EmbeddingGemma 2: The Developer Guide"
source: "Google Developers Blog"
category: "技术工程"
score: 73
published: ""
link: "https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/"
tags: ["EmbeddingGemma 2", "Matryoshka", "768维"]
---

# EmbeddingGemma 2: The Developer Guide

EmbeddingGemma 2开发者指南：统一768维空间，支持Matryoshka截断至128维。

[阅读原文](https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/)

## 内容

EmbeddingGemma 2 is a compact, open-source multimodal embedding model that maps text, code, images, video, and audio into a unified 768-dimensional space. Developers can use the sentence-transformers library to selectively load modular modality encoders—ranging from 270M to 740M parameters—to optimize memory usage. Additionally, Matryoshka Representation Learning enables dynamic dimension truncation down to 128d, significantly reducing vector database storage requirements while maintaining high retrieval performance.
