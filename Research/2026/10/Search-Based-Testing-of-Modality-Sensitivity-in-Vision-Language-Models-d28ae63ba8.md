---
title: "Search-Based Testing of Modality Sensitivity in Vision Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32360"
tags: ["MoST", "模态敏感性", "VLM鲁棒性"]
---

# Search-Based Testing of Modality Sensitivity in Vision Language Models

MoST用多目标搜索组合图文扰动，发现单独评估模态会遗漏联合扰动引发的VLM失败。

[阅读原文](https://arxiv.org/abs/2610.32360)

## 内容

arXiv:2610.32360v1 Announce Type: new
Abstract: Vision-language models (VLMs) process images and text jointly, yet robustness evaluations often perturb these inputs separately or assess only predefined corruption levels. Such evaluations provide limited evidence of which modality is more susceptible to perturbations and whether smaller changes across both modalities can jointly expose failures. We present MoST, a black-box testing framework that characterizes modality sensitivity by comparing image-only, text-only, and joint perturbations. MoST uses multi-objective search to select and combine perturbations and adjust their severity, seeking prediction degradation while limiting changes to images and prompts. We evaluate MoST on four VLMs performing object localization on ImageNet and driving images. The models exhibit distinct sensitivities: textual perturbations dominate for some, whereas others are susceptible across both modalities. In several configurations, joint perturbations match or exceed the effectiveness of single-modality perturbations with smaller modifications to each input. In a human study, 60-76% of assessments across models judge the perturbed inputs sufficiently understandable to perform the task, and human localization is more accurate than that of the corresponding VLMs. These results show that evaluating modalities separately can overlook failure-inducing combinations and that modality sensitivity provides a more detailed account of VLM robustness than aggregate failure rates alone.
