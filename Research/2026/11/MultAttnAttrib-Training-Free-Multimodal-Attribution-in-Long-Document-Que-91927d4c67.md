---
title: "MultAttnAttrib: Training-Free Multimodal Attribution in Long Document Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.01420"
tags: ["MultAttnAttrib", "多模态归因", "长文档QA"]
---

# MultAttnAttrib: Training-Free Multimodal Attribution in Long Document Question Answering

提出免训练多模态归因方法MultAttnAttrib，利用注意力头定位长文档证据并降低延迟。

[阅读原文](https://arxiv.org/abs/2607.01420)

## 内容

arXiv:2607.01420v4 Announce Type: replace-cross
Abstract: As grounded QA systems are increasingly deployed in AI assistants, accurately attributing generated answers to evidence is critical for user trust and model safety. While unimodal attribution has been explored in depth, the multimodal setting remains under-researched. We introduce MultAttnAttrib, a training-free and label-supervised attribution method that reads a model's prefill pass, selected attention heads, and calibrated thresholds to locate source evidence within a document. Across four VLMs, we find that retrieval heads are broadly shared across modalities, but the highest-ranked retrieval heads are modality-specific, with image-retrieval heads consistently concentrated in deeper layers than text-retrieval heads. Given the lack of fine-grained multimodal attribution in long-form documents, we also propose MultAttrEval, which comes with validated ground-truth attributions across six domains. MultAttnAttrib outperforms every prompting and RAG configuration across all three regimes on Qwen3-VL while requiring one-seventh of the direct-prompting inference latency, and remains competitive with frontier models such as GPT-5.4.
