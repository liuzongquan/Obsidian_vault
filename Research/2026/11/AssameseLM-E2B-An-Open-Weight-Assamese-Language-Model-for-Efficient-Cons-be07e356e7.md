---
title: "AssameseLM-E2B: An Open-Weight Assamese Language Model for Efficient Consumer-Grade Deployment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06170"
tags: ["AssameseLM", "阿萨姆语", "低资源"]
---

# AssameseLM-E2B: An Open-Weight Assamese Language Model for Efficient Consumer-Grade Deployment

基于Gemma-4构建20亿参数阿萨姆语模型，扩展字节级BPE词表降低近500%分词开销。

[阅读原文](https://arxiv.org/abs/2611.06170)

## 内容

arXiv:2611.06170v1 Announce Type: cross
Abstract: While Large Language Models (LLMs) excel in high-resource languages, their performance often degrades in low-resource languages due to tokenization inefficiencies, generative instability, and linguistic interference. This paper presents AssameseLM-E2B and its instruction-tuned variant, AssameseLM-E2B-it, a 2-billion-parameter model adapted specifically for low resource Assamese language. Built upon the Gemma-4 architecture, the model incorporates an expanded byte-level BPE vocabulary to reduce tokenization overhead by nearly 500% compared with multilingual 2B--3B baselines. We employ a parameter-efficient Continual Pre-Training (CPT) pipeline with Hybrid LoRA, followed by Supervised Fine-Tuning (SFT) on a balanced, multi-domain dataset to enhance instruction-following and Retrieval-Augmented Generation (RAG) capabilities.
Evaluation demonstrates a Bits-per-Byte (BPB) score of 0.7488 on FLORES-200, alongside an overall RAG score of 96.7% and 100% refusal accuracy on adversarial unanswerable prompts. Comparative analysis reveals significant limitations in general-purpose baselines, including receptive-productive decoupling, generative degradation on Romanized Assamese, and unintended Bengali script assimilation. These results demonstrate the potential of parameter-efficient adaptation for developing capable, locally deployable language models for low-resource languages under constrained computational resources.
