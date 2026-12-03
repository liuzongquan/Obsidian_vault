---
title: "EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03156"
tags: ["事件相机", "视频语言模型", "边缘感知"]
---

# EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding

提出EventBridgeVLM用事件流决定RGB采样时机，以24%视觉Token达到接近精度。

[阅读原文](https://arxiv.org/abs/2612.03156)

## 内容

arXiv:2612.03156v1 Announce Type: cross
Abstract: Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However, the edge device still keeps capturing and encoding redundant frames that the VLM never uses, resulting in significant computation and energy waste. We introduce EventBridgeVLM, a novel VLM paradigm that keeps a low-power event camera active and uses its stream both to decide when to capture RGB frames and to represent the motion between them. EventBridgeVLM adopts a lightweight event encoder to track visual changes since the last RGB frame and trigger a new capture when the accumulated change signals one. Upon each trigger, it compresses the events recorded since the previous capture into compact tokens, further interleaves these event tokens with the RGB tokens in temporal order and feed them to the VLM for online inference. Across six video QA benchmarks, EventBridgeVLM achieves comparable accuracy (53.7% vs. 54.2%) at only 0.3 FPS using 24% of the visual tokens of a 2 FPS RGB baseline, while outperforming a 1 FPS baseline on all temporal benchmarks with less than half the tokens. It also transfers to real-world GenX320-RGB data without fine-tuning, with only a 0.7% sim-to-real gap, demonstrating the potential for low-power, always-on visual perception.
