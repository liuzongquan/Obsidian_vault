---
title: "Auditing Post-Training Unlearning in Diffusion Language Models using Sparse Autoencoders"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27652"
tags: ["扩散语言模型", "机器遗忘", "稀疏自编码器"]
---

# Auditing Post-Training Unlearning in Diffusion Language Models using Sparse Autoencoders

用稀疏自编码器审计LLaDA-8B的分阶段遗忘，特征动态明显但遗忘-保留权衡未稳定改善。

[阅读原文](https://arxiv.org/abs/2611.27652)

## 内容

arXiv:2611.27652v1 Announce Type: new
Abstract: Machine unlearning is an approach to privacy protection: it aims to remove the influence of designated data while preserving the model's behavior on information that should be retained. While a growing body of work investigates this objective in autoregressive large language models, machine unlearning remains underexplored in diffusion language models (DLMs). DLMs generate text through iterative denoising, exposing partially masked states whose internal representations change throughout the generation process. This raises a DLM-specific question: can selective forgetting improve by identifying forget-data-associated features and adapting their suppression across denoising stages? We conduct a controlled investigation of this question in LLaDA-8B-Instruct. To evaluate the unlearning of knowledge plausibly encoded during pre-training, we use WMDP as our forget-domain benchmark. Using top-k sparse autoencoders and denoising-state replay, we compare static and stage-adaptive feature suppression. We find substantial shifts in forget-data-associated features across denoising stages, but tracking these dynamics alone does not reliably improve the forget-retain trade-off at the evaluated operating points. Together, our study provides an initial empirical foundation for developing and evaluating machine unlearning as a post-training privacy mechanism in DLMs.
