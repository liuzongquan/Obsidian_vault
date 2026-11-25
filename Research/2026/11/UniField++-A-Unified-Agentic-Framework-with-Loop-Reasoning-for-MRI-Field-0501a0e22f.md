---
title: "UniField++: A Unified Agentic Framework with Loop Reasoning for MRI Field-Strength Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.22982"
tags: ["UniField++", "MRI场强增强", "流匹配循环推理"]
---

# UniField++: A Unified Agentic Framework with Loop Reasoning for MRI Field-Strength Enhancement

提出双智能体MRI场强增强框架，风险引导的循环推理使PSNR平均提升2.74dB、SSIM提升14.05个点。

[阅读原文](https://arxiv.org/abs/2610.22982)

## 内容

arXiv:2610.22982v3 Announce Type: replace
Abstract: Magnetic resonance imaging (MRI) field-strength enhancement seeks to combine the accessibility of low-field scanners with the image quality of high-field scanners. Yet, existing methods remain prone to anatomical hallucinations: scarce paired data limit knowledge of field-strength-dependent tissue contrast and anatomical visibility, while uniform processing leaves difficult brain regions with insufficient reasoning and refinement. To address these challenges by better coupling field-aware learning with region-adaptive reasoning and refinement, we propose UniField++, a two-agent framework for unified multi-field enhancement, including 64mT-to-3T and 3T-to-7T. Unified learning exposes both the vision-language model (VLM)-based planner and the flow-matching-based enhancer to field-dependent image characteristics across tasks. Trained with radiologists' annotations of field-dependent hallucination-prone brain regions and corresponding tissue- and anatomy-specific correction plans, the planner predicts regional risk and formulates targeted restoration strategies. Guided by these plans, the enhancer performs loop reasoning along the flow-matching trajectory, repeatedly processing high-risk brain regions for additional reasoning and refinement. Together, multi-field unification and risk-guided reasoning support anatomically faithful enhancement across field strengths. Across the evaluated tasks, UniField++ improves PSNR by an average of 2.74 dB and SSIM by 14.05 percentage points over comparison methods, with corresponding gains of 3.97 dB and 13.92 percentage points over the ablation baseline. It also maintains enhancement quality on an external cohort with an unseen field strength and improves downstream whole-brain segmentation Macro Dice by 0.1457 on average over original low-field inputs. Code: https://github.com/CUHK-AIM-Group/UniField\_plusplus.
