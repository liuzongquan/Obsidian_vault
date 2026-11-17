---
title: "A Comparative Evaluation of BERT-Based and LLM-Based Models for Indic Sentence Similarity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19356"
tags: ["印度语言相似度", "IndicSBERT", "LLM嵌入"]
---

# A Comparative Evaluation of BERT-Based and LLM-Based Models for Indic Sentence Similarity

论文比较8个BERT类与5个LLM类模型在10种印度语言句子相似度上的表现，IndicSBERT平均皮尔逊相关最高0.843。

[阅读原文](https://arxiv.org/abs/2611.19356)

## 内容

arXiv:2611.19356v1 Announce Type: new
Abstract: The relative effectiveness of BERT-based encoders and large language model (LLM)-based embeddings for Indic semantic textual similarity remains insufficiently characterized. We compare eight BERT-based and five LLM-based models on the 1,500-pair STS Benchmark development set translated into ten Indic languages and on the native Marathi MahaSTS test set. IndicSBERT achieves the highest Pearson correlation in all ten translated language sets, with a macro-average of 0.843, followed by BGE-M3 at 0.792. Harrier-270M is the strongest LLM-based model on translated STS-B, with a macro-average of 0.751. On MahaSTS, IndicSBERT and Bhasha-Embed-v0 achieve Pearson correlations of 0.901 and 0.900, respectively, while EmbeddingGemma leads the LLM-based models at 0.871. The highest-scoring BERT-based model thus exceeds the highest-scoring LLM-based model in both settings, although the magnitude of the difference varies across benchmarks. These findings indicate that LLM-derived embeddings do not uniformly improve Indic sentence similarity over established encoders and motivate evaluation that accounts for language coverage, task supervision, and benchmark construction.
