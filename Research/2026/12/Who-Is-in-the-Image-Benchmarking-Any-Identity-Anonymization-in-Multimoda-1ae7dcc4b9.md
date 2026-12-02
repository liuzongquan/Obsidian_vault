---
title: "Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01883"
tags: ["TUTUS", "身份匿名化", "多模态安全"]
---

# Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models

发布TUTUS基准评估MLLM身份匿名化，覆盖抑制、效用与鲁棒性；发现免训练方法易被绕过，视觉编码器对齐取得最佳权衡。

[阅读原文](https://arxiv.org/abs/2612.01883)

## 内容

arXiv:2612.01883v1 Announce Type: new
Abstract: We study the novel problem of preventing identity leakage of any individual in Multimodal Large Language Models (MLLMs). To enable standardized evaluation in this new setting, we introduce TUTUS, a multimodal benchmark that assesses anonymization along three complementary desiderata: identity suppression, utility preservation, and robustness to malicious inputs. Using TUTUS, we conduct a systematic evaluation of both training-free and post-training alignment strategies for identity anonymization across six MLLMs. We find that popular training-free methods, e.g., face blurring or prompt engineering, are brittle and easily bypassed, despite appearing effective under isolated metrics. We then investigate post-training using the training split of TUTUS: a preference dataset used to align models toward identity anonymization. Extensive analyses on various alignment strategies applied to different components of the model reveal that (i) stronger instruction-following models are more vulnerable to simple prompt-driven jailbreaks; (ii) identity suppression effectiveness and robustness depend critically on where alignment is applied, with vision-encoder tuning providing the best performance trade-offs; (iii) direct preference optimization exhibits smaller average seen-unseen performance gaps than unlearning objectives in the evaluated celebrity setting. Code, artifacts, and data available at https://simonecaldarella.github.io/who-is-in-the-image.
