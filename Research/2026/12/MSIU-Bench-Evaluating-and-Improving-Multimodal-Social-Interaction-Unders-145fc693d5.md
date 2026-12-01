---
title: "MSIU-Bench: Evaluating and Improving Multimodal Social Interaction Understanding in Multimodal LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40245"
tags: ["MSIU-Bench", "多模态社交理解", "LoRA微调"]
---

# MSIU-Bench: Evaluating and Improving Multimodal Social Interaction Understanding in Multimodal LLMs

发布MSIU-Bench含40417问答对，LoRA适配使开源模型核心任务提升25-31个百分点。

[阅读原文](https://arxiv.org/abs/2611.40245)

## 内容

arXiv:2611.40245v1 Announce Type: new
Abstract: Understanding conversations in video requires tracking who is speaking to whom, who is being referred to, and how participants' roles change over time. We introduce MSIU-Bench (Multimodal Social Interaction Understanding Benchmark), a dataset and benchmark for evaluating and improving these abilities in multimodal large language models (MLLMs). Its 24 tasks span three capability levels: social signal perception and identity grounding, current social interaction and referential reasoning, and dynamic interaction-state reasoning. MSIU-Bench contains 40,417 question-answer pairs across 4,260 video clips, including 28,332 training pairs. We evaluate 21 multimodal models on 8,116 test questions using three complementary components: Core, Binary, and description-based multiple-choice questions (Description-MCQ). Gemini-4-Argon leads the direct-inference baselines with a Core task-macro accuracy of 66.35%. However, it still makes errors in speaker-utterance grounding and often misses addressee shifts from the camera wearer to another participant. Supervised LoRA adaptation on the MSIU-Bench training set improves Core task-macro accuracy by 25.36-30.81 percentage points across four open-weight models. In particular, D-ORCA-8B-0210 improves from 37.59% to 62.95%, within 3.40 percentage points of Gemini-4-Argon. MSIU-Bench provides a foundation for assessing and improving multimodal social interaction understanding toward more socially capable intelligent systems. Our dataset, benchmark, and fine-tuned model checkpoints will be publicly available.
