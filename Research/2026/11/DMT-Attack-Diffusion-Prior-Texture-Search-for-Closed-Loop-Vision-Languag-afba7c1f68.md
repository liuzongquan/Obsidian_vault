---
title: "DMT-Attack: Diffusion-Prior Texture Search for Closed-Loop Vision-Language-Action Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25695"
tags: ["DMT-Attack", "VLA攻击", "扩散纹理"]
---

# DMT-Attack: Diffusion-Prior Texture Search for Closed-Loop Vision-Language-Action Policies

提出DMT-Attack用扩散模型搜索自然纹理干扰VLA视觉反馈，攻击成功率57.9%。

[阅读原文](https://arxiv.org/abs/2611.25695)

## 内容

arXiv:2611.25695v1 Announce Type: new
Abstract: Vision-language-action (VLA) policies rely on visual feedback throughout manipulation, making them vulnerable to persistent texture attacks. However, optimized patterns can stand out from their surroundings, making an attack easier to notice and its carrier more likely to be inspected or removed. To address this limitation, our key insight is to search the structured image distribution of a diffusion model for natural-looking textures while using closed-loop feedback to identify task-disruptive candidates. Based on this idea, we propose DMT-Attack, a gradient-free gray-box attack that generates textures for ordinary scene objects such as tablecloths. A frozen text-conditioned diffusion model defines the search space, and an eight-expert latent proposal network is initialized from evaluated teacher latents and refined using rollout feedback. We evaluate DMT-Attack against pi\_0.5 and OpenVLA-OFT across four LIBERO suites. DMT-Attack achieves a macro clean-conditioned attack success rate (cASR) of 57.9%, compared with 44.7% for UPA-RFAS and 19.7% for random natural textures. It also attains higher scene similarity and a lower clean-calibrated detector flag rate (45% versus 97.5-100% for optimized patch baselines). These results demonstrate that natural-looking textures can disrupt VLA visual feedback and closed-loop decision-making, motivating defenses that jointly assess visual appearance and task behavior.
