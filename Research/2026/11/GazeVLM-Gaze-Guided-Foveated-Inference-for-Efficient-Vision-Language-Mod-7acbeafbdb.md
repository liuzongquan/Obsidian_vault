---
title: "GazeVLM: Gaze-Guided Foveated Inference for Efficient Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.16476"
tags: ["GazeVLM", "注视引导", "VLM推理"]
---

# GazeVLM: Gaze-Guided Foveated Inference for Efficient Vision-Language Models

提出GazeVLM用人类注视引导VLM计算分配，最多减少84.2%视觉token。

[阅读原文](https://arxiv.org/abs/2509.16476)

## 内容

arXiv:2509.16476v2 Announce Type: replace
Abstract: Vision-language models (VLMs) achieve remarkable multimodal performance but introduce substantial computational cost due to the large number of visual tokens. Existing approaches typically rely on token pruning, sparse attention, or additional control modules, often introducing accuracy-efficiency trade-offs. This paper presents GazeVLM, a training-free framework that leverages human gaze as a natural guidance signal for efficient inference. GazeVLM allocates computation to gaze-relevant regions through a gaze-guided region-of-interest (ROI) representation and an optional two-scale design that preserves global context. We also construct GazeVLM-VQA, to the best of our knowledge, the first real-world wearable-gaze visual question answering (VQA) dataset specifically constructed for VLM inference, containing reference images, human gaze traces, and gaze-aligned question-answer pairs. Experiments on the GazeVLM-VQA benchmark demonstrate that GazeVLM improves both answer quality and efficiency across Qwen2.5-VL-3B/7B and Qwen3-VL-8B models. It reduces visual tokens by up to 84.2%, prefill FLOPs by up to 92.8%, and achieves up to 11.6 times prefill speedup, while improving answer-match accuracy by up to 8.6 percentage points (pp). These results show that aligning VLM computation with human visual attention provides a promising path toward efficient VLM inference. We publicly release the GazeVLM-VQA dataset (https://drive.google.com/drive/folders/1mdi-GezeIkmege3segUQCnvnK6P-skaw?usp=sharing).
