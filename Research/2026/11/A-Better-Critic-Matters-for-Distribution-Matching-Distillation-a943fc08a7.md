---
title: "A Better Critic Matters for Distribution Matching Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42135"
tags: ["DMD", "STAC", "扩散蒸馏"]
---

# A Better Critic Matters for Distribution Matching Distillation

研究DMD中critic容量与信息，提出联合缩放和步感知critic STAC，提升少步扩散蒸馏质量。

[阅读原文](https://arxiv.org/abs/2610.42135)

## 内容

arXiv:2610.42135v1 Announce Type: new
Abstract: Distribution Matching Distillation (DMD) trains a few-step student using the difference between a teacher's score and an online critic's estimate of the student distribution's score. We investigate what the critic needs, in capacity and in information, to provide a reliable training signal. On the capacity side, controlled experiments across seven SiT model sizes on ImageNet show that increasing teacher size while keeping a small critic fixed can degrade student quality and cause training collapse. Scaling the critic alongside the teacher, a strategy we call joint scaling, prevents collapse in our experiments and allows the student to benefit from larger teachers. On the information side, rather than forcing the critic to model a step-agnostic mixture of student outputs, we introduce a step-aware critic (STAC) that conditions on the student's generation step to estimate step-specific scores. Together, joint scaling and STAC consistently improve few-step distillation across class-conditional ImageNet generation, text-to-image generation with SDXL and FLUX.2, and text-to-video generation with Wan2.1.
