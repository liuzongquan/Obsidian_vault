---
title: "Fine-Tuning Large Language Models for Relation Extraction within a Retrieval-Augmented Generation Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2406.14745"
tags: ["关系抽取", "RAG", "Llama2微调"]
---

# Fine-Tuning Large Language Models for Relation Extraction within a Retrieval-Augmented Generation Framework

在RAG框架下微调Llama2-7B等模型做关系抽取，在TACRED系列数据集上超过此前方法。

[阅读原文](https://arxiv.org/abs/2406.14745)

## 内容

arXiv:2406.14745v3 Announce Type: replace-cross
Abstract: Information Extraction (IE) plays a pivotal role in transforming unstructured data into structured formats, such as Knowledge Graphs. One of the main tasks within IE is Relation Extraction (RE), which identifies relations between entities in text data. This process enriches the semantic understanding of documents, enabling more precise information retrieval and query answering. Recent works leveraging pre-trained language models have demonstrated significant performance improvements in RE. In the current era of Large Language Models (LLMs), fine-tuning these LLMs can mitigate the limitations of zero-shot RE methods, particularly in overcoming the domain adaptation challenges inherent in RE. This work explores not only the effectiveness of fine-tuned LLMs but also their integration into a Retrieval-Augmented Generation (RAG)-based RE approach to address domain adaptation challenges when general-purpose LLMs serve as generators within the RAG framework. Empirical evaluations on the TACRED, TACRED-Revisited (TACREV), and Re-TACRED datasets reveal substantial performance improvements with fine-tuned LLMs, such as Llama2-7B, Mistral-7B, and Flan-T5 Large and surpass previous methods on these datasets.
