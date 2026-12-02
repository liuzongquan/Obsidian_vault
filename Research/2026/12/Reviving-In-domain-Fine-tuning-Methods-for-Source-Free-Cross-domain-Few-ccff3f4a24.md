---
title: "Reviving In-domain Fine-tuning Methods for Source-Free Cross-domain Few-shot Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11659"
tags: ["CLIP微调", "跨域小样本", "注意力修正"]
---

# Reviving In-domain Fine-tuning Methods for Source-Free Cross-domain Few-shot Learning

分析CDFSL中LoRA优于提示微调的原因，并提出即插即用的语义探针注意力修正框架。

[阅读原文](https://arxiv.org/abs/2605.11659)

## 内容

arXiv:2605.11659v3 Announce Type: replace-cross
Abstract: Cross-Domain Few-Shot Learning (CDFSL) aims to adapt large-scale pretrained models to specialized target domains with limited samples, yet the few-shot fine-tuning of vision-language models like CLIP remains underexplored. By establishing multiple fine-tuning baselines of CLIP for CDFSL, we find adapter-based methods (e.g., LoRA) consistently outperform prompt-based ones (e.g., MaPLe), contrary to in-domain scenarios. To make those effective in-domain methods competitive again in CDFSL, we analyze this phenomenon and discover LoRA's superiority stems from rectifying the collapsed attention of visual CLS token, enhancing modality alignment and class separation by focusing on text-related visual regions. Further, we find textual EOS token exhibit much better attention to visual samples, and CLIP's standard contrastive loss weakly constrains modality alignment. Based on these insights, we propose Semantic Probe, a plug-and-play attention rectification framework for both adapter- and prompt-based methods. Extensive experiments on four CDFSL benchmarks validate our rationale, achieving strong performance and benefiting both fine-tuning paradigms. Codes will be released.
