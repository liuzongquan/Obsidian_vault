---
title: "Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05142"
tags: ["少步扩散", "蒸馏学生", "S-Finish"]
---

# Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students

S-Finish保留教师前N-1步、用公开蒸馏学生计算最后一步，SD1.5与SD3上人类偏好率85%和64%胜过教师末步。

[阅读原文](https://arxiv.org/abs/2612.05142)

## 内容

arXiv:2612.05142v1 Announce Type: new
Abstract: In few-step text-to-image diffusion, DDIM, DPM-Solver++ and flow-matching Euler end with an update that returns the denoiser's posterior-mean estimate, averaging out the detail the last noisy latent leaves undecided. Keeping the preceding trajectory fixed and replacing only this update by the ODE solution from the same latent closes 14-48% of the four-step HPSv2.1 gap to a long run on SD1.5, SDXL, SD3 and FLUX.1-dev, yet removes only 2-8% of the squared distance to the long run's image: the last update mainly decides how well the image is rendered. A distilled student approximates this solution in one evaluation. Our Student Finish (S-Finish) keeps the teacher's first N-1 updates and computes the last with the model's public distilled student, without training or added network evaluations. Blind human raters preferred S-Finish over the teacher's own last update on held-out prompts in 85% and 87% of non-tie judgements on SD1.5 (Hyper-SD, LCM) and in 64% on SD3, and it raises HPSv2.1 by 0.008-0.038 on all four models. At equal cost, the student alone scores higher on learned preference, but on SD1.5 S-Finish stays closer to real photographs: on held-out COCO prompts, seven evaluations with the Hyper-SD finish reach the KID of the 50-evaluation teacher.
