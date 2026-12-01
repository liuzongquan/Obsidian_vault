---
title: "QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41884"
tags: ["魁北克法语", "区域语言标记", "对比基准"]
---

# QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers

发布QFrBLiMa对比基准，含1205句对241个区域语言标记，Gemini零样本顺序鲁棒准确率93.53%最高。

[阅读原文](https://arxiv.org/abs/2611.41884)

## 内容

arXiv:2611.41884v1 Announce Type: new
Abstract: Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Metropolitan French. Grounded in the Grand dictionnaire terminologique, it comprises 1,205 sentence pairs covering 241 linguistic markers across 12 thematic categories. We evaluate two widely used classification strategies: zero-shot prompting of large language models (LLMs) and supervised fine-tuning of BERT-family classifiers. Our experiments involve eight LLMs and five encoders fine-tuned using a separate corpus of 938,484 labeled text samples. Under their respective evaluation protocols, Gemini achieves the highest LLM order-robust accuracy (93.53%), while CamemBERT achieves the highest encoder strict pairwise accuracy (72.45%). The two strategies exhibit complementary recognition patterns. Our analyses show that stronger preferences do not necessarily accompany higher accuracy, candidate order substantially affects several LLMs, and source-based classification transfers imperfectly to regional lexical recognition. Moreover, identifying the relevant variants does not guarantee correct regional attribution. These findings motivate dedicated contrastive evaluation of regional linguistic knowledge beyond general multilingual capabilities. The methodology can be adapted to other linguistic varieties. The benchmark, code, and experimental results are publicly available on GitHub, and the benchmark and five fine-tuned classifiers are available on Hugging Face.
