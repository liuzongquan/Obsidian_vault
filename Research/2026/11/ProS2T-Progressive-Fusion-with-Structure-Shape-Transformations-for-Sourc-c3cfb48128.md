---
title: "ProS2T: Progressive Fusion with Structure-Shape Transformations for Source-Free Domain Adaptation from Scratch"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.02604"
tags: ["ProS2T", "无源域适应", "视觉语言引导"]
---

# ProS2T: Progressive Fusion with Structure-Shape Transformations for Source-Free Domain Adaptation from Scratch

提出全无源域适应设定与ProS2T方法，用结构与形状双视图渐进融合生成伪标签，多基准达竞争性能。

[阅读原文](https://arxiv.org/abs/2605.02604)

## 内容

arXiv:2605.02604v2 Announce Type: replace
Abstract: Most Vision-Language (ViL)-guided works for source-free domain adaptation (SFDA) still rely on source-trained models. In those methods, we observe that different source models yield close final performance on the same target domain, suggesting the source initialization may has limited impact. Motivated by this, we propose ViL-guided Fully-Source-Free Domain Adaptation (VF-SFDA) setting, which trains a target model from scratch using only unlabeled target data and a pretrained ViL model. Reliable ViL supervision is therefore critical, however, resizing and cropping during pre-processing can distort object shape or remove important structural cues, leading to inaccurate predictions. To address this, we propose Progressive Fusion with Structure-Shape Transformations (ProS2T). Its S2 module constructs complementary views: Structure Priority retains more image content, while Shape Priority largely preserves object proportions. Guided by our analysis of adaptation dynamics, ProS2T progressively fuses each view's ViL prediction with the same target model prediction to form two candidates, then selects the more confident one to generate hard pseudo-labels to supervise the target model, whose predictions guide ViL prompt updates. Experiments on Office-Home, VisDA-C, and DomainNet-126 demonstrate that ProS2T achieves competitive or state-of-the-art performance compared to existing SFDA methods, despite operating under a stricter setting. Moreover, S2T improves ViL zero-shot classification and existing ViL-guided SFDA methods as a plug-and-play module.
