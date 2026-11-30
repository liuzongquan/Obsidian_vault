---
title: "Reducing Hallucinations in Multimodal LLMs with Modality-Aware Sparse Autoencoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36866"
tags: ["MA-SAE", "多模态幻觉", "DPO"]
---

# Reducing Hallucinations in Multimodal LLMs with Modality-Aware Sparse Autoencoders

提出MA-SAE分离视觉、文本与跨模态特征生成视觉接地评分用于偏好标注，在三个MLLM骨干上降低幻觉。

[阅读原文](https://arxiv.org/abs/2611.36866)

## 内容

arXiv:2611.36866v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) often hallucinate visual content absent from input images. Preference optimization is a common post-training approach to mitigate hallucinations, but existing preference signals often rely on LLM judges that can favor linguistic style over visual grounding. We thus introduce Modality-Aware Sparse Autoencoders (MA-SAE), an SAE architecture that separates vision-specific, text-specific, and cross-modal features to provide a visual grounding signal for preference labeling. By isolating modality-specific patterns, such as hedging and stylistic scaffolding, MA-SAE learns interpretable cross-modal features from which we derive a grounding score measuring how well a response is supported by the image. Using its grounding score for preference labeling, MA-SAE substantially reduces hallucinations under Direct Preference Optimization (DPO), consistently outperforming LLM-as-Judge and other preference-labeling methods across three MLLM backbones and three benchmarks. The grounding signal further transfers to mDPO and on-policy preference tuning, where MA-SAE achieves strong overall performance. Further analysis shows that MA-SAE learns more coherent and better-aligned cross-modal features than existing SAE baselines, achieving the best performance across five feature-quality metrics. These results show that interpretable cross-modal features can provide a direct signal of visual grounding, offering an alternative to LLM-as-Judge supervision.
