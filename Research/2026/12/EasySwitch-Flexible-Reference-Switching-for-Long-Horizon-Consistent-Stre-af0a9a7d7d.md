---
title: "EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05000"
tags: ["流式数字人", "参考切换", "长时一致"]
---

# EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars

EasySwitch将参考存储与使用解耦，实现长时流式数字人中的参考主体切换与重现，并构建评测基准。

[阅读原文](https://arxiv.org/abs/2612.05000)

## 内容

arXiv:2612.05000v1 Announce Type: new
Abstract: Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and its use during generation may unintentionally alter the avatar or background, leading to long-horizon inconsistency. To address these challenges, we propose EasySwitch, which decouples persistent reference storage from content-dependent reference use. Specifically, we design a persistent reference memory that retains semantic and appearance features by reference ID across video chunks. Meanwhile, we introduce a content-adaptive reference modulator that selectively fuses these features according to the content being generated. We construct EasySwitch-bench to evaluate reference switching and revisiting. Experiments on this benchmark and two public datasets show improved reference fidelity, avatar similarity, and visual quality over the evaluated baselines. Our code will be made publicly available.
