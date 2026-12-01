---
title: "Learning Transformation-Induced Representational Differences for Multilingual AI-Generated Text Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39357"
tags: ["AI文本检测", "多语言", "语义变换"]
---

# Learning Transformation-Induced Representational Differences for Multilingual AI-Generated Text Detection

提出M-TRUST与RED，用保义变换作压力测试检测多语言AI生成文本，覆盖11种语言13个数据集。

[阅读原文](https://arxiv.org/abs/2611.39357)

## 内容

arXiv:2611.39357v1 Announce Type: new
Abstract: As Large Language Models (LLMs) continue to advance and become increasingly multilingual, distinguishing between human-authored and LLM-generated text is crucial for preserving trust and integrity in information dissemination, public discourse, and digital ecosystems. However, existing studies on AI-generated text detection have predominantly focused on English, leaving significant research gaps in low-resource languages. This study proposes two novel methods, Multilingual Text Recognition Using Semantic Transformations (M-TRUST) and Residual Drift for AI-Text Detection (RED), for detecting multilingual AI-generated text. Our proposed methods, M-TRUST and RED, leverage semantically preserving text transformations as stress tests to distinguish AI-generated from human-authored text. Meanwhile, the M-TRUST model employs multilingual XLM-RoBERTa to explicitly attend to the original and transformed variants, enabling it to capture token-level divergences. In contrast, the RED method measures residual differences between the embeddings of the original and transformed texts to quantify the difference between the original and transformed texts. We conduct our experiments and ablation studies over 13 datasets spanning across 11 linguistically diverse languages, including low-resource languages. Experimental results and ablation studies demonstrate that the proposed methods outperform existing state-of-the-art approaches across datasets spanning linguistically diverse languages. Furthermore, the proposed approaches effectively distinguished AI-generated text and human-authored text across linguistically diverse languages, including low-resource languages, and demonstrated generalisation to unseen text generators and text transformation models.
