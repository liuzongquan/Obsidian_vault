---
title: "Hypothesis-Evidence Interaction for Localizing Open-Ended Image Forgeries"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29156"
tags: ["图像篡改定位", "证据交互", "假设修正"]
---

# Hypothesis-Evidence Interaction for Localizing Open-Ended Image Forgeries

提出假设-证据交互框架，按证据支持度选择性修正定位图，提升AI生成篡改的定位效果。

[阅读原文](https://arxiv.org/abs/2607.29156)

## 内容

arXiv:2607.29156v2 Announce Type: replace
Abstract: As generative models and editing tools continue to evolve, image forgeries become more diverse in their manipulation patterns and forensic traces. Although these forgeries can still leave useful forensic evidence, the traces are often weak and unevenly reliable across regions, making accurate localization difficult. Revising a prediction may recover missed manipulations but can also introduce new errors, making it necessary to assess whether the available evidence supports each revision. We propose a hypothesis--vidence interaction framework that treats a localization map as a hypothesis to be progressively evaluated and revised using forensic evidence. A contextual candidate generator proposes revised localization maps, while a shared Hypothesis-Evidence Assessment module learns to compare the current and candidate hypotheses using the same forensic evidence. Their relative support guides selective updates, so each revision depends on how well the proposed change agrees with the evidence in the input image. The updated hypothesis then informs subsequent generation and assessment, allowing localization decisions to be reconsidered over multiple steps under diverse manipulation conditions. Experiments on conventional and AI-generated manipulation benchmarks show improved localization, with larger gains on AI-generated forgeries that reflect the evolving diversity and open-ended nature of image manipulation, demonstrating the effectiveness of hypothesis-evidence interaction for open-ended forgery localization.
