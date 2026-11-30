---
title: "ERASCORE: Reference-Free Evaluation of Scene-Consistent Object Removal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37589"
tags: ["ERASCORE", "物体移除", "无参考评测"]
---

# ERASCORE: Reference-Free Evaluation of Scene-Consistent Object Removal

提出ERASCORE无参考物体移除评测，用全局场景键和几何幻觉项匹配人类排序。

[阅读原文](https://arxiv.org/abs/2611.37589)

## 内容

arXiv:2611.37589v1 Announce Type: new
Abstract: Evaluating object removal is challenging because ground-truth images are difficult to obtain and multiple fills can be valid for the same mask. Existing reference-free metrics construct contextual references from the removal result, restrict them to the mask neighborhood, or pool scene elements into a summary. We argue that a reliable reference should come from the original image, cover the entire unmasked scene, and keep scene elements separate. Following these principles, ERASCORE constructs patch-level Global Scene Keys from the original image and matches each removed-region patch to its nearest key independently in semantic and perceptual feature spaces. A geometry-aware hallucination term further checks object-like structures against scene regions and depth. ERASCORE requires no clean reference image, task-specific training, or weights fitted to human judgments. On 808 image-mask pairs from three benchmarks ranked by 117 participants, ERASCORE agrees with human rankings more closely than all 29 baselines, including GPT-4o and Gemini-2.5-Pro judges, achieving a Spearman correlation of 0.6739 and leading on every benchmark. Controlled ablations show that each reference principle contributes on its own. A lightweight variant runs about nine times faster while maintaining nearly the same agreement with human rankings.
