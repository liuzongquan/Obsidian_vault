---
title: "Training-Free Improvement with Translation-Instruction Soft-Token Injection for Indonesian Retrieval Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05132"
tags: ["软token", "印尼语RAG", "免训练"]
---

# Training-Free Improvement with Translation-Instruction Soft-Token Injection for Indonesian Retrieval Augmented Generation

将翻译指令压缩为软token注入嵌入空间，免训练提升印尼语检索，15个设置中11个更优。

[阅读原文](https://arxiv.org/abs/2612.05132)

## 内容

arXiv:2612.05132v1 Announce Type: new
Abstract: Off-the-shelf multilingual text-embedding models often underperform on Indonesian relative to high-resource languages such as English, and the usual remedy, fine-tuning, is costly and must be repeated whenever the base model changes. We study whether embedding quality on Indonesian can be improved without any parameter updates, using only interventions on the model input. We first show that prepending or appending a short natural-language translation-instruction to each text can shift its embedding toward the representation space of a higher-resource language, where the model is stronger; our hypothesis is that this shift yields a higher-quality embedding vector, one that produces better pairwise similarity and retrieval performance, and we tested this directly on downstream benchmarks. We then propose a training-free method that compresses such an instruction into a single dense vector, a soft token, and injects it directly in embedding space at inference time. The soft token is computed once from an unlabeled corpus by pooling the instruction's token embeddings using the attention each instruction token receives, and is reused across all inputs. Because the injection acts only on the input embedding sequence, it is compatible with standard inference engines such as vLLM. On three Indonesian benchmarks covering semantic relatedness and retrieval, and across five recent open-weight embedding models, a training-free input-side intervention improves over the untuned baseline in most model and task settings (11 of 15).
