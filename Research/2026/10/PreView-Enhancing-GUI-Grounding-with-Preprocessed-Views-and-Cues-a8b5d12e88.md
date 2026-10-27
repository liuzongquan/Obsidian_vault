---
title: "PreView: Enhancing GUI Grounding with Preprocessed Views and Cues"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33645"
tags: ["PreView", "GUI定位", "裁剪放大"]
---

# PreView: Enhancing GUI Grounding with Preprocessed Views and Cues

提出PreView预处理视图与线索，免训练提升多个GUI定位模型平均准确率。

[阅读原文](https://arxiv.org/abs/2610.33645)

## 内容

arXiv:2610.33645v1 Announce Type: cross
Abstract: GUI grounding requires locating small controls in cluttered screenshots and identifying which control a natural-language instruction refers to. Cropping and enlargement can expose local detail, but the resulting image may still leave ambiguity about the intended target. We propose PreView, an auxiliary preprocessor that improves the inputs to an existing grounding model without further training that model. PreView prepares two complementary types of input features: task-relevant views for localization and candidate-specific cues for target understanding. A trained lightweight auxiliary model predicts and refines a center, crops the screenshot into a local view, and enlarges that view for zoomed-in grounding. It also prepares a visual cue (i.e., a red-circle marker with a location hint) and a textual cue describing the candidate's identity or function. The frozen grounding model uses the prepared inputs to predict the final click. Across five benchmarks, PreView improves the average grounding accuracy of Qwen3-VL-2B, OS-Atlas-4B, and Qwen3-VL-4B without further training these grounding models. Extensive analyses examine the contributions of views and cues, center refinement, and visual input budgets.
