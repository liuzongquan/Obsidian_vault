---
title: "MedInstructBench: Vision-Audio-Language Benchmark Towards Procedural Step Segmentation and Captioning in Medical Instructional Videos"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03656"
tags: ["MedInstructBench", "医疗视频", "步骤分割"]
---

# MedInstructBench: Vision-Audio-Language Benchmark Towards Procedural Step Segmentation and Captioning in Medical Instructional Videos

论文提出视觉-音频-语言医疗教学视频基准，含1,974测试问答片段与10.4K训练语料，并给出时序、语义与粒度三层评测框架。

[阅读原文](https://arxiv.org/abs/2612.03656)

## 内容

arXiv:2612.03656v1 Announce Type: cross
Abstract: Medical instructional videos are one of the main ways to learn health-related procedures. Yet, understanding them requires more than recognizing what is shown: a procedure unfolds as a sequence of steps that may be demonstrated on screen, spoken in narration, or shown as on-screen text, each at a precise moment in time. Existing medical video benchmarks focus on answer localization or vision-only captioning, and lack both a precise, modality-aware definition of a procedural step and training data at scale. To bridge this gap, we present MedInstructBench, a vision-audio-language benchmark for dense procedural video captioning. We define an explicit omni-modal step protocol, covering atomic instructions, a step's onset at its first appearance in any modality, and strict temporal continuity. Under this protocol, we build a test set of 1,974 question-clip pairs from 737 videos through a human-anchored pipeline, in which up to three human annotations per clip are fused with automatic boundary signals by an LLM, checked by an LLM judge and verified by human annotators. We further build a training corpus of 10.4K question-clip pairs, named MedInstruct10K. To provide a robust evaluation for our benchmark, we define a comprehensive framework with evaluation metrics measuring temporal grounding, annotation granularity and captioning quality of the models. We evaluate baseline models based on the Qwen2.5-Omni family, leveraging our corpus for supervised fine-tuning followed by GRPO with temporal, semantic, and granularity rewards. Comparative experiments show the importance of a holistic evaluation of the models' generated outputs, and that state-of-the-art open-source omni LLMs are outperformed by our fine-tuned ones.
