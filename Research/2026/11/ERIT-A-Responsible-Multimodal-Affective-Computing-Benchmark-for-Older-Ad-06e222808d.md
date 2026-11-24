---
title: "ERIT: A Responsible Multimodal Affective Computing Benchmark for Older-Adult Emotion Recognition in the Wild"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2407.17772"
tags: ["ERIT", "老年人情绪识别", "多模态基准"]
---

# ERIT: A Responsible Multimodal Affective Computing Benchmark for Older-Adult Emotion Recognition in the Wild

提出ERIT基准，以固定帧与转写文本控制图文融合，评测VLM老年人情绪识别。

[阅读原文](https://arxiv.org/abs/2407.17772)

## 内容

arXiv:2407.17772v2 Announce Type: replace-cross
Abstract: We introduce a controlled evaluation setting for image-text fusion in older adult emotion recognition, instantiated in the ERIT benchmark. Many existing video-based emotion datasets rely on frame sampling during evaluation, and differences in how frames are sampled can substantially affect results - yet such details are seldom disclosed, limiting reproducibility and fair comparison. ERIT removes this source of variability by pairing representative annotated frames with corresponding transcribed speech, so that each sample has fixed visual and textual inputs. The dataset covers seven emotions (anger, disgust, fear, happiness, sadness, surprise, and neutral), and is designed primarily as a controlled evaluation resource for the underrepresented population of older adults. We evaluate ERIT in zero-shot settings with LLaVA-NeXT, Qwen2-VL, GPT-4V, and GPT-4o, and also fine-tune LLaVA-NeXT with LoRA, comparing results using strict, multi-label, and balanced accuracies. We show that multimodal fusion improves ambiguity-aware metrics but remains visually dominated under strict evaluation, exposing limitations of current VLMs for older-adult affect recognition. Robustness and label agreement experiments show how age-related facial morphology introduces misclassifications, and how cross-modal label disagreement (e.g., happy text / sad image) influences fusion results.
