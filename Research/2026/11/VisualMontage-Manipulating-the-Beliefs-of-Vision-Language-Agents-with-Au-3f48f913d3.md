---
title: "VisualMontage: Manipulating the Beliefs of Vision-Language Agents with Authentic Image Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34603"
tags: ["Montage", "视觉认知攻击", "VLM智能体"]
---

# VisualMontage: Manipulating the Beliefs of Vision-Language Agents with Authentic Image Sequences

论文提出VisualMontage，用真实图像序列诱导VLM智能体接受目标claim，跨模型平均攻击成功率61.93%-68.71%。

[阅读原文](https://arxiv.org/abs/2611.34603)

## 内容

arXiv:2611.34603v1 Announce Type: cross
Abstract: As agents based on vision-language models (VLMs) increasingly interpret social-media content, errors in their analysis may lend credibility to rumors and amplify their spread. In this paper, we study the problem of visual cognitive collusion, in which coordinated posts combine authentic images and locally faithful captions to induce VLM agents to infer and accept attacker-chosen target claims through their own reasoning. To enable systematic evaluation of this cognitive threat, we introduce a new benchmark comprising 544 target cases and 33.2K candidate images across eight application domains. We further propose VisualMontage, a multi-agent framework for simulating such attacks through narrative planning, image selection and ordering, and caption assignment under iterative review. We evaluate this threat through extensive experiments across 12 vision-language models, examining modality effects, production-team components, and downstream defenses. Using identical attack feeds across models without victim-specific optimization, we demonstrate cross-model transferability, achieving mean attack success rates of 61.93% for proprietary models and 68.71% for open-weight models. Moreover, 92.65% of generated feeds pass independent model-based validity auditing. Even after downstream review, residual attack success rates range from 35.3% to 76.7% across the evaluated configurations. Our additional controlled comparisons further reveal that captions can improve model-rated posting naturalness while reducing attack success. Together, these findings reveal a novel cognitive threat in social-media interpretation and motivate safeguards that assess how authentic posts jointly shape agents' reasoning and conclusions.
