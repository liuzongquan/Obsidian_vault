---
title: "Practice in Text, Act in Pixels: Correcting Where Perception Fails"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22722"
tags: ["GUI智能体", "读屏对齐", "截图预算"]
---

# Practice in Text, Act in Pixels: Correcting Where Perception Fails

发现GUI智能体从文本到截图的失败源于读屏器系统性误读，把少量截图预算用于对齐读屏器可将成功率从55.6%提至80.9%。

[阅读原文](https://arxiv.org/abs/2611.22722)

## 内容

arXiv:2611.22722v1 Announce Type: new
Abstract: GUI agents can learn cheaply from a text view of an interface and act on screenshots through a vision-language screen reader. Yet on a simulated mobile platform with a low-cost reader, policies that complete most tasks in text fail on many of the same tasks on screenshots. We ask where a small budget of real screenshots is best spent to close this gap. We find that the reader's misreads are systematic and recur on the same interface elements. Noise matched to the reader's error rates, a natural sim-to-real remedy, misses this structure, and in a pre-specified comparison it did not beat training the policy directly on screenshots. We therefore correct the misreads at their source with reader alignment, which fine-tunes the reader on screenshots paired with their text views. The reader learns to output each screen's text view, as in text practice, and the policy stays unchanged. Spent on the reader, the screenshot budget gives 80.9% full-task success on new task instances, against 55.6% when spent on training the policy. Given the same labeled screenshots, adapting the reader also beats adapting the policy, and a single aligned reader improves every text-trained policy we tried without retraining any of them.
