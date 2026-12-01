---
title: "JaRS: Contrast-Free Localization of Memorized Regions in Diffusion Models via Jacobian Row Sums"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18024"
tags: ["JaRS", "扩散模型", "记忆定位"]
---

# JaRS: Contrast-Free Localization of Memorized Regions in Diffusion Models via Jacobian Row Sums

提出基于雅可比行和的JaRS和JaRS+，无需对比参考图即可定位扩散模型记忆区域，在10个设置中8个优于对比方法。

[阅读原文](https://arxiv.org/abs/2611.18024)

## 内容

arXiv:2611.18024v2 Announce Type: replace
Abstract: Diffusion models sometimes memorize and reproduce regions of their training images. Addressing this problem is critical because unintended memorization creates legal liabilities, such as copyright infringement, and poses major privacy risks by leaking sensitive data. We aim to localize these regions. Existing contrast-based methods use the diagonal of the denoiser Jacobian, which reflects the posterior variance of each pixel. However, a small diagonal entry is ambiguous: it arises both from memorization and from averaging over many neighboring pixels in smooth regions. To resolve this ambiguity, these methods subtract a reference map, which requires a second evaluation with a null prompt or an earlier checkpoint. Unconditional models have no null prompt, and earlier checkpoints are rarely released. We show that Jacobian \emph{row sums} (JaRS), unlike the diagonal, separate memorization from local averaging without a reference map. Pairing JaRS with an image-level detection score computed from the JaRS map at an earlier denoising step yields JaRS+. Across Stable Diffusion v1.4 and v2.1, Realistic Vision v5.1, and an unconditional diffusion Transformer (DiT), JaRS+ outperforms contrast-based localization methods in 8 of 10 settings.
