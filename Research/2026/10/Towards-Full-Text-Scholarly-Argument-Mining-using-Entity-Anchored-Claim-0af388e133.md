---
title: "Towards Full-Text Scholarly Argument Mining using Entity-Anchored Claim Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40196"
tags: ["论点挖掘", "实体锚定", "学术全文"]
---

# Towards Full-Text Scholarly Argument Mining using Entity-Anchored Claim Extraction

用任务、数据集、模型等科学实体锚定抽取学术全文论点，以LLM多数投票构建银标数据，微调编码器超过小规模人工金标训练。

[阅读原文](https://arxiv.org/abs/2610.40196)

## 内容

arXiv:2610.40196v1 Announce Type: new
Abstract: Argument mining in full-text scholarly articles remains an important yet challenging task. This difficulty stems not only from the need to model long-distance dependencies but also from the substantial effort required to annotate sentence-level argumentative components throughout lengthy documents. To address these challenges, we introduce a novel approach that leverages scientific entity mentions (e.g., tasks, datasets, and models) to identify and structure claims in scholarly literature. We validate our approach through a case study involving 50 full-text research papers on sentiment analysis. We first establish a reliable human gold standard (Krippendorff's $\alpha = 0.80$), identifying 113 claim-bearing sentences and extracting 199 structured claim records from 300 candidate sentences. To address the annotation bottleneck, we employ a majority-voting ensemble of large language models (LLMs) to generate a silver-standard dataset comprising 1,487 claims. Encoders fine-tuned exclusively on the silver-standard dataset outperform those trained on a small human-annotated gold-standard dataset and demonstrate strong zero-shot transfer to NLP papers outside the training corpus.
