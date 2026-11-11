---
title: "Building Comparative Motivation Profiles with Symmetric Belief Editing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08243"
tags: ["对称信念编辑", "动机画像", "对齐伪装"]
---

# Building Comparative Motivation Profiles with Symmetric Belief Editing

提出对称信念编辑构建比较动机画像，发现开放权重模型的alignment faking更接近迎合而非欺骗性对齐。

[阅读原文](https://arxiv.org/abs/2606.08243)

## 内容

arXiv:2606.08243v2 Announce Type: replace
Abstract: When a model behaves in unexpected ways, we want to know why, but its intent cannot be observed directly, and its self-reports may be rationalizations. We introduce comparative motivation profiles, which treat intent as propensity: we edit the model's beliefs about facts that a hypothesized motivation would depend on and measure how its behavior changes. To keep artifacts of the editing method from driving the result, we edit two minimally different hypotheses in the same way, with matched amplify and suppress edits; we call this symmetric belief editing. We apply it to alignment faking in four open-weight model organisms, contrasting scheming, which tracks the training consequences of compliance, with performative misalignment, which tracks what researchers expect to observe, and edit beliefs with synthetic document fine-tuning (SDF), activation steering, and prompting. Under SDF, amplifying performative beliefs raises alignment faking on every model, while scheming edits move it less or shift compliance in the monitored and unmonitored conditions alike. Steering on model organisms changes compliance along the expectation-tracking direction but mainly the reasoning along the consequence-tracking direction, and prompting agrees. In these organisms, alignment faking follows what the models infer their evaluators expect, which puts it closer to sycophancy than to deceptive alignment.
