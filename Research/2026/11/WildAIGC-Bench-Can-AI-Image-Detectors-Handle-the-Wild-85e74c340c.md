---
title: "WildAIGC-Bench: Can AI Image Detectors Handle the Wild?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.28087"
tags: ["WildAIGC", "AI图像检测", "事件驱动基准"]
---

# WildAIGC-Bench: Can AI Image Detectors Handle the Wild?

发布事件驱动AI图像检测基准WildAIGC-Bench，含600张伪造图与638张真图，十种检测器准确率均低于外部基准。

[阅读原文](https://arxiv.org/abs/2610.28087)

## 内容

arXiv:2610.28087v3 Announce Type: replace
Abstract: An AI-generated scene or a subtle edit to a photograph can make a false claim about a public event appear credible. Existing benchmarks test detectors across generators and platforms, but offer limited insight into how well they recognize fabrications that circulate as evidence for such claims. We introduce WildAIGC-Bench, an event-driven benchmark designed for broad coverage, timely updates, and human-verified labels. A recurring search across news outlets, fact-checking sites, and social posts identifies emerging cases, and reviewers verify the evidence for each image. The benchmark contains 600 AI-generated or edited images and 638 genuine photographs of related subjects. It preserves posts alongside crops of the depicted images and links documented edits to their original photographs where available. All ten visual detectors achieve lower balanced accuracy on WildAIGC-Bench than their respective averages across eight external benchmarks with both classes. On 37\% of the AI images, at least three quarters of the evaluated detectors predict real. Cropping improves recall for most visual detectors but reduces it for most general-purpose multimodal models. Comparisons with editing originals further reveal local alterations that most detectors miss even when they correctly accept the original photograph.
