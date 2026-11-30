---
title: "Efficient domain-adaptation of Whisper on resource constrained devices"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36405"
tags: ["Whisper", "LoRA微调", "端侧语音"]
---

# Efficient domain-adaptation of Whisper on resource constrained devices

用LoRA对Whisper做领域微调，并在资源受限移动设备上验证离线识别提升。

[阅读原文](https://arxiv.org/abs/2611.36405)

## 内容

arXiv:2611.36405v1 Announce Type: cross
Abstract: Mobile speech recognition presents a persistent dilemma: rely on complex and expensive domain-specifically tuned cloud infrastructure or deploy generic on-device models that suf- fer from poor domain adaptation. The evolution of edge devices in terms of computational capabilities opens new avenues to bridge this gap. Achieving the high accuracy of resource- intensive cloud systems on constrained edge hardware drives the demand for algorithmic optimization, particularly through modern techniques that fine-tune foundational models for offline, on-device inference. In this work, we propose a novel pipeline for the domain-specific fine-tuning of foundational speech models for offline, on-device inference. Specifically, we apply Low-Rank Adaptation to the Whisper architecture, deploying and evaluating the optimized model on portable, resource-constrained hardware against real-world audio data. To prove the methodology robustness, datasets across various domains, languages and audio qualities were used. Results highlight that this on-device adaptation significantly improves speech recognition accuracy against baseline models. This research has a major impact mainly in high-stakes edge scenarios, offering critical advantages in strict data privacy, offline availability, reduced operational costs, and increased portability using commodity devices.
