---
title: "Coupled or Independent? Fault Coupling in Agentic Medical Vision Systems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40913"
tags: ["视觉智能体", "故障耦合", "PAD-UFES-20"]
---

# Coupled or Independent? Fault Coupling in Agentic Medical Vision Systems

提出工具型医学视觉智能体的故障耦合分类法，发现传感器污染可使工具与推理通道同时出错，硬标签比较无法检测联合失败。

[阅读原文](https://arxiv.org/abs/2610.40913)

## 内容

arXiv:2610.40913v1 Announce Type: new
Abstract: Vision-language agents equipped with tools expose intermediate outputs for inspection and comparison with the model's reasoning, which may offer safety benefits over single-shot models. This paper tests that potential benefit when the sensor reading itself is untrusted, so that the tool and reasoning channels share a common visual fault. We consider a dermatology agent based on segmentation, contrastive retrieval, and an iterative vision-language reasoner and define a coupling taxonomy that distinguishes single-channel errors from joint errors that agree or disagree. On PAD-UFES-20, we show that typographic injection produces detectable directional retrieval capture, whereas physical corruption does not. Crop-first retrieval preserves the payload at a readable scale and produces 55% joint wrong agreement across all cases (71% of faulty cases); full-image retrieval produces 35% (43%). Under a binary decision, if both channels are wrong, their predictions must agree, so hard-label channel comparison cannot detect joint failures, limiting disagreement recall to 0.29 (crop-first) versus 0.57 (full-image). The direction of the order effect is reproduced on the independent HIBA test set.
