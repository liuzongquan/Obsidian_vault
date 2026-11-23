---
title: "Jagged Robustness: Uneven Safety Transfer and Emerging Vulnerabilities under LLM Quantization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27424"
tags: ["量化鲁棒性", "安全退化", "对抗后缀"]
---

# Jagged Robustness: Uneven Safety Transfer and Emerging Vulnerabilities under LLM Quantization

论文审计量化对模型能力与安全的影响，发现Qwen3-4B量化后护栏与偏见退化而真实性稳定，并展示对全精度无害的对抗后缀可越狱量化模型。

[阅读原文](https://arxiv.org/abs/2611.27424)

## 内容

arXiv:2611.27424v1 Announce Type: new
Abstract: Quantization enables efficient inference in language models through model parameter compression. This work audits the impact of quantization on capability and safety domains including model safeguards, instruction-following, ethics and bias. Through benchmarks, we find that model safeguards and bias can degrade under quantization, while other capabilities such as truthfulness remain more stable in Qwen3-4B. We define this uneven transfer of LLM capabilities under quantization as Jagged Robustness. We find multiple factors driving Jagged Robustness: task complexity, evaluation method and generation coherence. Moreover, we verify the degradation of model safeguards by observing increased compliance with unsafe requests under quantization, and demonstrate universal adversarial suffix attacks that are benign for the full model but jailbreak quantized models. The findings indicate that it is risky to assume that the performance and robustness can transfer evenly across different capability domains from full models to quantized models.
