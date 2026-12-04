---
title: "WildAIGC-Bench: Can AI Image Detectors Handle the Wild?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.28087"
tags: ["WildAIGC-Bench", "AI图像检测", "事实核查"]
---

# WildAIGC-Bench: Can AI Image Detectors Handle the Wild?

构建事件驱动的600张AI生成图检测基准，显示十个检测器在真实传播场景下均衡准确率普遍下降。

[阅读原文](https://arxiv.org/abs/2610.28087)

## 内容

arXiv:2610.28087v5 Announce Type: replace
Abstract: An AI-generated scene or a subtle edit to a photograph can make a false claim about a public event appear credible. Existing benchmarks test detectors across generators and platforms, but offer limited insight into how well they recognize fabrications that circulate as evidence for such claims. We introduce WildAIGC-Bench, an event-driven benchmark designed for broad coverage, timely updates, and human-verified labels. A recurring search across news outlets, fact-checking sites, and social posts identifies emerging cases, and reviewers verify the evidence for each image. The benchmark contains 600 AI-generated or edited images and 638 genuine photographs of related subjects. It preserves posts alongside crops of the depicted images and links documented edits to their original photographs where available. All ten visual detectors achieve lower balanced accuracy on WildAIGC-Bench than their respective averages across eight external benchmarks with both classes. On 37\% of the AI images, at least three quarters of the evaluated detectors predict real. Cropping improves recall for most visual detectors but reduces it for most general-purpose multimodal models. Comparisons with editing originals further reveal local alterations that most detectors miss even when they correctly accept the original photograph.
