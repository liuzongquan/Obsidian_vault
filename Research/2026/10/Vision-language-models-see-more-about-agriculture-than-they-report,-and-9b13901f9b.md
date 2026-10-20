---
title: "Vision-language models see more about agriculture than they report, and test-time scaling remains bounded by parametric knowledge"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.09417"
tags: ["农业VLM", "线性探针", "测试时扩展"]
---

# Vision-language models see more about agriculture than they report, and test-time scaling remains bounded by parametric knowledge

基于118个分类与54个检测农业数据集发现VLM视觉特征线性可分，瓶颈在下游表达，测试时技能记忆循环收益有限且有回退。

[阅读原文](https://arxiv.org/abs/2609.09417)

## 内容

arXiv:2609.09417v3 Announce Type: replace
Abstract: Vision-language models (VLMs) show promise for agricultural diagnosis but fail unpredictably in zero-shot settings. We test whether this stems from poor visual features or an inability to verbalize what the model already perceives, using a benchmark spanning classification and detection drawn from 118 AgML classification and 54 detection datasets. Linear probing shows agricultural features are linearly separable in frozen VLM vision towers, with Gemma-4-31B's encoder reaching F1-macro of 0.60--0.78 across tasks and approaching the vision-only DINOv3 backbone, indicating the bottleneck lies downstream of perception. We then test whether test-time scaling, an iterative in-context skill-memory loop, can close this gap without updating weights. Gains are modest and inconsistent. Skill-memory improves classification accuracy by up to 3.1 points on three of four tasks while regressing on species, with gains concentrated on classes seen during optimization and unseen classes regressing. Detection F1 is effectively unchanged (0.412 to 0.421), though an oracle filtering condition reaches 0.432 F1, revealing real headroom unconstrained prompting fails to surface. These results indicate VLMs see more agricultural features than they report, but test-time scaling alone fails to surface that hidden parametric knowledge, motivating agentic approaches grounded in external, retrievable knowledge.
