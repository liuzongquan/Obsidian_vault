---
title: "SHINE: A Scalable In-Context Hypernetwork for Mapping Context to LoRA in a Single Pass"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.06358"
tags: ["SHINE", "超网络", "LoRA生成"]
---

# SHINE: A Scalable In-Context Hypernetwork for Mapping Context to LoRA in a Single Pass

提出SHINE超网络，单次前向将上下文映射为高质量LoRA适配器，无需微调更新LLM参数。

[阅读原文](https://arxiv.org/abs/2602.06358)

## 内容

arXiv:2602.06358v4 Announce Type: replace-cross
Abstract: We propose SHINE (Scalable Hyper In-context NEtwork), a scalable hypernetwork that can map diverse meaningful contexts into high-quality LoRA adapters for large language models (LLMs). By reusing the frozen LLM's own parameters in an in-context hypernetwork design and introducing architectural innovations, SHINE overcomes key limitations of prior hypernetworks and achieves strong expressive power with a relatively small number of parameters. We introduce a pretraining and instruction fine-tuning pipeline, and train our hypernetwork to generate high quality LoRA adapters from diverse meaningful contexts in a single forward pass. It updates LLM parameters without any fine-tuning, and immediately enables complex question answering tasks related to the context without directly accessing the context, effectively transforming in-context knowledge to in-parameter knowledge in one pass. Our work achieves outstanding results on various tasks, greatly saves time, computation and memory costs compared to SFT-based LLM adaptation, and shows great potential for scaling. Our code is available at https://github.com/MuLabPKU/SHINE
