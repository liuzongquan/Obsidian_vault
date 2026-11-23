---
title: "StepX-OPD: Rethinking Multi-Teacher On-Policy Distillation in Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04386"
tags: ["StepX-OPD", "多教师蒸馏", "少步扩散"]
---

# StepX-OPD: Rethinking Multi-Teacher On-Policy Distillation in Diffusion Models

提出StepX-OPD，将多教师能力整合与少步蒸馏合并；在SD3.5-Medium与FLUX.1-dev四步方法中均分最高，省约37% GPU小时。

[阅读原文](https://arxiv.org/abs/2611.04386)

## 内容

arXiv:2611.04386v2 Announce Type: replace
Abstract: A deployable text-to-image diffusion model must hold several capabilities at once, such as instruction following, text rendering and human preference, and must sample in a few steps. Capabilities and few-step sampling are built in separate stages: a full-step model first consolidates capabilities through multi-teacher on-policy distillation, then serves as a fixed teacher for step distillation. Every full-step model we evaluate scores lower once compressed, and the second stage cannot begin until the first finishes. We introduce StepX-OPD, which merges the two stages: one student acquires every capability while learning to sample in a few steps, so frozen specialists supervise it on the states its own rollout visits rather than on a longer trajectory it never runs. Motivated by a decomposition of the rollout's KL, we also regress the student's velocity on the low-noise part of the rollout. Separately, we find that capability integration makes models write prompt words into images on prompts that never asked for text, and we give a variant that lowers it. We evaluate on SD3.5-Medium and FLUX.1-dev across instruction following, text rendering, image quality and human preference. On both architectures, StepX-OPD attains the highest normalized average score among the four-step methods compared and exceeds the forty-step Flow-OPD model, and on SD3.5-Medium it trains with about 37% fewer GPU-hours than sequential DiffusionOPD followed by step distillation.
