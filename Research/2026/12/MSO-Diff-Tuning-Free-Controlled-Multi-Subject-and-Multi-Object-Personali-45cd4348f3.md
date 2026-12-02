---
title: "MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01052"
tags: ["MSO-Diff", "多主体个性化", "文生图"]
---

# MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models

提出免调优注意力路由框架MSO-Diff，通过自注意力空间掩码与token组交叉注意力，缓解多主体个性化中的身份串扰与属性泄漏。

[阅读原文](https://arxiv.org/abs/2612.01052)

## 内容

arXiv:2612.01052v1 Announce Type: new
Abstract: Text-to-image diffusion models can personalize a single subject with high fidelity, but they remain unreliable when several reference subjects and wearable objects must coexist in one image. The main failure modes are identity bleeding, where visual features of different references mix through self-attention, and attribute leakage, where accessories or attributes are attached to the wrong subject through unconstrained cross-attention. We present MSO-Diff, a simple tuning-free attention-routing framework that jointly separates reference identity flow and subject-object token binding. Its Multi-Object-Subject Attention Module (MOSAM) combines two inference-time interventions: Multi-Object-Subject Self-Attention (MOSSA), which routes reference key-value features only to their assigned target boxes using a hard spatial logit mask, and Token Group Cross-Attention (TGCA), which binds subject and attribute token groups to the same spatial region through local boosting and out-of-region suppression. On a controlled multi-concept benchmark, MSO-Diff improves identity preservation and spatial grounding over tuning-based and tuning-free baselines while retaining competitive text alignment. Qualitative results further show that the proposed routing reduces cross-subject feature mixing and accessory swaps in challenging multi-subject multi-object prompts.
