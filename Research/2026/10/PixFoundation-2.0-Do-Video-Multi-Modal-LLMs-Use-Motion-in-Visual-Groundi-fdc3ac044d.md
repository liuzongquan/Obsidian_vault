---
title: "PixFoundation 2.0: Do Video Multi-Modal LLMs Use Motion in Visual Grounding?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.02807"
tags: ["PixFoundation 2.0", "运动中心", "视频Grounding"]
---

# PixFoundation 2.0: Do Video Multi-Modal LLMs Use Motion in Visual Grounding?

提出以运动为中心的视频MLLM评测探针与MoCentric-Bench，指出单帧基线常可匹敌先前方法。

[阅读原文](https://arxiv.org/abs/2509.02807)

## 内容

arXiv:2509.02807v2 Announce Type: replace
Abstract: Multi-modal large language models (MLLMs) have shown impressive generalization across tasks using images and text modalities. While their extension to video has enabled tasks such as video question answering and video captioning, their pixel-level visual grounding abilities are less studied. In this work, we raise the pertinent question of whether motion is used in pixel-level visual grounding and whether video MLLMs can segment objects based on natural language expressions describing their motion patterns. We identify the shortcomings in the current benchmarks, where we show that a single frame can often suffice for capturing the referring expression without any temporal reasoning. To address this, we introduce novel motion-centric probing, particularly designed for the visual grounding task, to study video MLLMs' ability to identify true motion from a fake one and their ability to grasp the ordering of motion. Consequently, we introduce MoCentric-Bench, a motion-centric benchmark designed to evaluate video MLLMs based on their ability to capture the interaction between motion and language, rather than relying primarily on static cues. We further establish strong single-image baselines that either match or surpass prior methods. Finally, we explore a simple motion-centric adaptation that provides state-of-the-art performance on our MoCentric-Bench. Code is available at https://msiam.github.io/PixFoundationSeries/.
