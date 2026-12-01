---
title: "Categorical Prior Lock-in: Why In-Context Learning Fails for Structured Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11961"
tags: ["上下文学习", "类别先验锁定", "表格数据"]
---

# Categorical Prior Lock-in: Why In-Context Learning Fails for Structured Data

发现ICL难以复现高基数类别特征的频率，称为类别先验锁定；LoRA微调可将类别TVD降低4.5-5.8倍。

[阅读原文](https://arxiv.org/abs/2606.11961)

## 内容

arXiv:2606.11961v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly used as conditional generators for structured data, relying on in-context learning (ICL) to adapt to new distributions without parameter updates. We investigate how far ICL can reproduce the distributions of tabular data, comparing ICL with up to 100 record-level demonstrations against LoRA fine-tuning, GReaT and CTGAN, using two 7B open-weight models on three datasets. ICL quickly improves numerical fidelity: with ten demonstrations, Qwen2.5-7B reduces the numerical total variation distance (TVD) from 0.44-0.55 to 0.18-0.22. ICL, however, does not reproduce the frequencies of categorical features with 12 to 494 values: their TVD is still at least 0.21 at 100 demonstrations, a pattern we term categorical prior lock-in. LoRA fine-tuning on 10% of each table lowers the mean categorical TVD of Qwen2.5-7B by a factor of 4.5 to 5.8 relative to ICL with 100 demonstrations. Samples from all LoRA configurations also lie closer to original records (distance-to-closest-record ratio of 0.57-0.99, versus above 1.0 for all ICL configurations), a trade-off between distributional fidelity and proximity to original records that matters for privacy. Two membership inference attacks show no signal under ICL and at most a small one after LoRA fine-tuning.
