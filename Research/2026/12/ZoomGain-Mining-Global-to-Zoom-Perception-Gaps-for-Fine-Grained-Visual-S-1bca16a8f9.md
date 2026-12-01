---
title: "ZoomGain: Mining Global-to-Zoom Perception Gaps for Fine-Grained Visual Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14076"
tags: ["ZoomGain", "细粒度视觉", "视觉监督"]
---

# ZoomGain: Mining Global-to-Zoom Perception Gaps for Fine-Grained Visual Supervision

利用全局与放大视图的感知差构建问答数据，仅9K样本训练使4B/9B模型超越多个数百亿参数模型。

[阅读原文](https://arxiv.org/abs/2611.14076)

## 内容

arXiv:2611.14076v2 Announce Type: replace-cross
Abstract: Fine-grained visual perception requires Vision-Language Models (VLMs) to locate and interpret subtle evidence within complex scenes. Constructing supervision for this ability is challenging: each question must unambiguously identify its target in the full image, and answering it correctly must require fine-grained visual evidence. Checking both requirements makes manual annotation labor-intensive. Automatic data generation is also difficult because VLMs often ignore the very details in the full image, but the same models can often recognize such details once the relevant region is zoomed in. We exploit this global-to-zoom perception gap and introduce \textbf{ZoomGain}, a data construction pipeline that constructs questions about the full image from visual information \textbf{gain}ed \textit{only} by \textbf{zoom}ing in. To resolve ambiguity when referring to a target in the full image, ZoomGain checks the uniqueness of the target's referring expression via multiple models grounding. It also verifies answers on the zoomed view, filters out language-prior questions, and specifically constructs distractors. With this pipeline and human-only screening (no manual QA editing), we build ZoomGainBench, a 1,000-question bilingual benchmark on which the best of 28 VLMs achieves only 61.08. Failure analysis reveals that models favor a particular type of distractor. Beyond evaluation, training on just 9K ZoomGain samples substantially improves the perception capabilities of our 4B/9B models, enabling them to outperform several hundred-billion-parameter models. These results establish global-to-zoom perception gaps as a practical basis for scaling fine-grained visual supervision for both evaluation and training. Pipeline code and data will be released after publication. Our code is available at https://github.com/inclusionAI/ZoomGain.
