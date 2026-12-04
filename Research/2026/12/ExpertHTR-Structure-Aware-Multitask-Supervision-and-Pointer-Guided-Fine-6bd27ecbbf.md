---
title: "ExpertHTR: Structure-Aware Multitask Supervision and Pointer-Guided Fine-Grained Experts for Page-Level Handwritten Text Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.12705"
tags: ["ExpertHTR", "PF-MoE", "手写识别"]
---

# ExpertHTR: Structure-Aware Multitask Supervision and Pointer-Guided Fine-Grained Experts for Page-Level Handwritten Text Recognition

ExpertHTR用指针引导细粒度专家混合，在七套手写数据集上降低字符错误率并减少跳行重复。

[阅读原文](https://arxiv.org/abs/2609.12705)

## 内容

arXiv:2609.12705v2 Announce Type: replace
Abstract: Vision-language models (VLMs) offer a single generative interface for page-level handwritten text recognition (HTR), but two obstacles limit them. Annotated handwriting collections are small and heterogeneous, and the visual tokens of a VLM are coarse: after patch merging, each token typically summarizes a region of about $32\times32$ pixels. We propose ExpertHTR, which addresses both. At the supervision level, annotations from seven collections are mapped to a common Page-Region-Line representation, from which four complementary tasks are derived without additional labels: Page Transcription, Physical Line Counting, Text-to-Line Localization, and Line-Span Transcription. At the model level, a pointer-guided fine-grained Mixture-of-Experts (PF-MoE) enables selected decoder layers to retrieve fine-grained visual features: a pointer initialized from the layer's own attention selects, for every generated token, multi-scale convolutional cells at 8-, 16-, and 32-pixel strides, and routed experts inject these features through a gated correction without adding visual tokens. On 1,327 test pages from seven modern and historical benchmarks in six languages, a single Qwen3.5-0.8B checkpoint reaches a character error rate (CER) of 6.81%, compared with 8.81% for the same multitask model without PF-MoE, and 2.96% CER on IAM, compared with 4.16% for the best published specialized system. With a churro-3B backbone, ExpertHTR obtains the lowest Bentham CER of all evaluated systems (2.79%). Ablations and analyses show that the fine-grained features mainly stabilize long generation, reducing skipped lines, repeated lines, and repetition loops, and help identify cancelled and illegible text. Without supervision, the pointer concentrates on the finest stride. The code is available at https://github.com/DAIR-Group/ExpertHTR.
