---
title: "Measurement-Aware Multimodal LLM for No-Reference Low-Dose CT Quality Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08754"
tags: ["MLLM", "低剂量CT", "图像质量评估"]
---

# Measurement-Aware Multimodal LLM for No-Reference Low-Dose CT Quality Assessment

基于Qwen构建测量感知MLLM，将六项图像测量以百分位文本输入，LDCT-IQA 2023综合分2.735。

[阅读原文](https://arxiv.org/abs/2611.08754)

## 内容

arXiv:2611.08754v1 Announce Type: cross
Abstract: No-reference image quality assessment (IQA) of low-dose CT predicts the score that radiologists would assign to a slice without a full-dose reference, as needed to compare dose protocols and denoisers. Trained CT IQA networks agree well with radiologists but output only a score, whereas multimodal large language models (MLLMs) can explain a score but perform poorly on CT when only prompted. We propose a measurement-aware MLLM, built on Qwen3.8-27B, that rates a slice from its image together with six image-domain measurements of noise, sharpness, high-frequency content and streaks, given to the language model as percentiles in text. On the LDCT-IQA 2023 test set, it reaches an Overall score of 2.735, on par with the retrained challenge winner (2.735) and MedSigLIP-FiLM (2.713), and substantially above its base MLLM used as a zero-shot agent. Shuffling the measurements at test time reduces the score by 0.048, mostly through noise, but the same measurements also lead the model to assign higher scores to over-smoothed denoised images.
