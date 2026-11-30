---
title: "ReState: Noise-Level-Aware State Correction for Training-Free Object Removal in Few-Step Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.21287"
tags: ["ReState", "目标移除", "少步扩散"]
---

# ReState: Noise-Level-Aware State Correction for Training-Free Object Removal in Few-Step Diffusion Models

发现少步蒸馏扩散的首个前向即定型掩码内预测，提出噪声级感知状态校正，掩码PSNR平均提升3.17dB。

[阅读原文](https://arxiv.org/abs/2610.21287)

## 内容

arXiv:2610.21287v2 Announce Type: replace
Abstract: Training-free object removal commonly redirects self-attention away from the target region, but on few-step distilled diffusion models this often leaves object-shaped residuals. We identify a temporal mismatch: a structured prediction forms inside the mask at the first forward, and the short trajectory offers few later chances to revise it, while attention rerouting acts mainly in later steps. Across four distilled backbones, magnitude-matched single-forward interventions show that background-directed state correction affects the final result more than attention rerouting. We therefore propose ReState, which corrects the masked clean prediction toward background evidence retrieved from the input using a noise-level-aware weight that vanishes at the final forward. ReState retains object-excluding attention as a complementary constraint and adds no denoiser evaluations. Across two paired benchmarks and two few-step backbones, ReState achieves the best masked PSNR, SSIM, and LPIPS among training-free methods, improving PSNR by 3.17 dB on average over the strongest baseline. On OBER-Test, it also outperforms DesignEdit and Attentive Eraser at their native step counts on all three metrics, at more than 12x lower latency. The same configuration transfers to two additional distilled backbones without retuning. Code will be released upon publication. Project page: https://tdrlee.github.io/ReState
