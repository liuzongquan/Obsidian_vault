---
title: "One Image Is Enough: Self-Generated Supervision for Personalizing Human Video Diffusion at Test Time"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02964"
tags: ["单图个性化", "人体视频扩散", "测试时适配"]
---

# One Image Is Enough: Self-Generated Supervision for Personalizing Human Video Diffusion at Test Time

用姿态条件生成器自造伪真值帧并训练低秩适配器，单张参考图即可个性化人体视频生成。

[阅读原文](https://arxiv.org/abs/2611.02964)

## 内容

arXiv:2611.02964v1 Announce Type: new
Abstract: Pose-driven human video diffusion animates a person from a single reference image and a target pose sequence, yet it struggles to preserve identity, rendering the face and garments unfaithfully as the pose departs from it. Personalization is the standard remedy, but its supervision is missing: one image fixes identity at a single pose, while a multi-pose subject video cannot be assumed in practice. Instead, we synthesize the missing supervision. A domain-tuned, pose-conditioned generator produces pseudo-ground-truth frames at selected key poses. An inference-time reference-only sampler steers these candidates toward the subject and keeps the most identity-consistent. A per-subject low-rank adapter then trains on static clips of them, configured from the reference alone, with no subject video, ground truth, or labels. Although lower in fidelity, these synthetic frames supervise more effectively than real ones. Real frames as captured carry motion that erodes the temporal prior, while a static clip conveys appearance alone. On TikTok and UBC Fashion, the adapted model improves the base on every metric, inverts the identity-versus-motion trade-off, and matches or surpasses adaptation on five real frames despite using none. Code and weights are available at https://github.com/SadmanPinon/one-image-is-enough.
