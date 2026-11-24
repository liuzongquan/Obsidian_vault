---
title: "Instruction-Free Tuning of Large Vision Language Models for Medical Instruction Following"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.19482"
tags: ["代理指令微调", "医学LVLM", "免指令调优"]
---

# Instruction-Free Tuning of Large Vision Language Models for Medical Instruction Following

提出免指令调优方法，仅用图像-描述对并通过代理指令EMA更新，在多个医学VQA数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2603.19482)

## 内容

arXiv:2603.19482v3 Announce Type: replace
Abstract: Large vision language models (LVLMs) have demonstrated impressive performance across a wide range of tasks. These capabilities largely stem from visual instruction tuning, which fine-tunes models on datasets consisting of curated image-instruction-output triplets. However, in the medical domain, constructing large-scale, high-quality instruction datasets is particularly challenging because curation by clinical experts is costly and difficult to scale. To address this issue, we propose an instruction-free tuning approach that reduces reliance on manually curated or generated instructions, leveraging only image-description pairs for fine-tuning. Specifically, we introduce a proxy instruction as a replacement for curated text instructions, which preserves the instruction-following capability of the pre-trained LVLM. By gradually updating the proxy instruction via an exponential moving average, we promote updates to parameters that remain valid during inference. Consequently, the fine-tuned LVLM can flexibly respond to domain-specific instructions, even though explicit instructions are absent during fine-tuning. Additionally, we incorporate a response shuffling strategy to mitigate the model's over-reliance on previous words, facilitating more effective fine-tuning. Our approach achieves state-of-the-art accuracy on multiple-choice visual question answering tasks across SKINCON, WBCAtt, CBIS, and MIMIC-CXR datasets, significantly enhancing the fine-tuning efficiency of LVLMs in medical domains.
