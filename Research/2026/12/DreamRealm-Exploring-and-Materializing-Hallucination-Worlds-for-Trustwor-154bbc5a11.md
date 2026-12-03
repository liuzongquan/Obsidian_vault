---
title: "DreamRealm: Exploring and Materializing Hallucination Worlds for Trustworthy Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06433"
tags: ["DreamRealm", "视觉幻觉", "RealmMatch"]
---

# DreamRealm: Exploring and Materializing Hallucination Worlds for Trustworthy Vision-Language Models

论文提出 DreamRealm，将模型自身幻觉编辑成图并对齐图文，在 18 项设置中 16 项提升。

[阅读原文](https://arxiv.org/abs/2611.06433)

## 内容

arXiv:2611.06433v4 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) remain prone to visual hallucinations when correct responses depend on subtle visual details. One line of post-training methods constructs visual contrasts through image retrieval, generation, or editing to improve fine-grained perception. However, these contrasts are not built around the model's own hallucinations, making it difficult to ensure that supervision targets its actual perceptual confusions. Another line suppresses hallucinated outputs through response correction or preference learning under fixed image conditions. We introduce DreamRealm, a post-training framework that explores diverse latent hallucinated responses, minimally edits original images to make them valid, and trains the model to assign each response to its supporting image. Our data construction pipeline, RealmForgePipe, mines observed and latent hallucinations from a target model and materializes them through image editing. Using hallucinations mined separately from each target model studied in this work, we construct the Realized Hallucination Dataset (RealmSet). Our training objective, RealmMatch, constructs a likelihood score matrix across image-response combinations and combines supervised fine-tuning on matched image-response pairs with bidirectional contrastive losses to reinforce correct matches and suppress mismatches. Across three target models and six visual perception and hallucination benchmarks, DreamRealm improves performance in 16 of 18 model-benchmark settings. On Qwen3.5-9B, DreamRealm improves aAcc on the hallucination benchmark HallusionBench by 8.4 percentage points. We will release code, weights, and RealmSet upon publication.
