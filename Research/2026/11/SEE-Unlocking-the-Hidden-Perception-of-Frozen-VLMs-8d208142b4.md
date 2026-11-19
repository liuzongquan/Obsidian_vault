---
title: "SEE: Unlocking the Hidden Perception of Frozen VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23962"
tags: ["SEE", "VLM感知", "无训练"]
---

# SEE: Unlocking the Hidden Perception of Frozen VLMs

提出免训练方法SEE，让冻结VLM在低置信时重新放大候选区域作答，提升小目标和文本密集图像表现。

[阅读原文](https://arxiv.org/abs/2611.23962)

## 内容

arXiv:2611.23962v1 Announce Type: cross
Abstract: Vision-language models (VLMs) grasp the overall content of an image but often miss the fine details a question hinges on, such as a small object in a large photo or a number in a dense infographic. Yet even when their answer is wrong, the region they point to often contains the evidence. We introduce Self-Elicited Evidence (SEE), a training-free method that lets a frozen VLM look again where it points. When the initial answer has low confidence, SEE prompts the model to propose regions where the details may appear, answers the question on these enlarged crops, and aggregates the answers with the original prediction through confidence-weighted voting. The model also answers with its own transcript, which helps on text-rich images. SEE needs no detector or OCR engine. Across five backbones, SEE improves every small-object benchmark by 2.3-13.1 points and outperforms five training-free baselines on small objects. With SEE, Qwen3.5-4B surpasses the direct answer of Qwen3.5-9B and matches the 6 times larger Qwen3.5-27B.
