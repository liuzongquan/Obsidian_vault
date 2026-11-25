---
title: "Grounding Language Models in Revealed Audience Behavior"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31999"
tags: ["受众行为", "点击预测", "模型接地"]
---

# Grounding Language Models in Revealed Audience Behavior

用点击行为微调受众模拟模型，8B模型点击预测准确率从约50%升至86.5%。

[阅读原文](https://arxiv.org/abs/2611.31999)

## 内容

arXiv:2611.31999v1 Announce Type: new
Abstract: Language models are increasingly used to simulate how an audience will respond to a headline or a post, and such simulators are validated against what people say. We validate them against what people do. We call a model grounded in revealed audience behavior when it is fine-tuned on records of what audiences actually clicked, liked or watched, and we ask not only whether asking a model falls short of grounding it, as prior work found, but why and where. Why: the gap is a property of the training signal, not mainly of model size or prompting. The same 8B model is right about half the time when asked which headline readers will click and 86.5% of the time when grounded in the clicks; the strongest prompting we tried only matches a text classifier; a grounded 0.6B model beats every prompted frontier model in our runs; and whether the clicks are fitted as counts or as shares makes no detectable difference in a pre-registered test. The asked 8B model also reproduces stated-preference cues, favoring question headlines that in fact lower clicks. Where: across four behaviors, grounding wins where the text carries the signal (short-video likes, +20 points on 200 pre-registered videos), only ties an asked model given the reader's history (news clicks), and nothing text-only gets far from chance on watch time. Code, adapters and run outputs will be released.
