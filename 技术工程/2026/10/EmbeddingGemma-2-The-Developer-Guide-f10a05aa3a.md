---
title: "EmbeddingGemma 2: The Developer Guide"
source: "Google Developers Blog"
category: "技术工程"
score: 77
published: ""
link: "https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/"
tags: ["EmbeddingGemma 2", "768维", "Matryoshka"]
---

# EmbeddingGemma 2: The Developer Guide

EmbeddingGemma 2开发者指南介绍其768维统一空间、模块化模态编码器与128维动态截断能力。

[阅读原文](https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/)

## 内容

EmbeddingGemma 2 is a compact, open-source multimodal embedding model that maps text, code, images, video, and audio into a unified 768-dimensional space. Developers can use the sentence-transformers library to selectively load modular modality encoders—ranging from 270M to 740M parameters—to optimize memory usage. Additionally, Matryoshka Representation Learning enables dynamic dimension truncation down to 128d, significantly reducing vector database storage requirements while maintaining high retrieval performance.
