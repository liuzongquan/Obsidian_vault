---
title: "Color Equivariant Representations Enable Illumination Robust Diffusion Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35860"
tags: ["CARROT", "光照不变", "扩散策略"]
---

# Color Equivariant Representations Enable Illumination Robust Diffusion Policies

提出视觉编码器对全局亮度平移等变的扩散策略CARROT，在多种光照扰动下任务成功率最高。

[阅读原文](https://arxiv.org/abs/2611.35860)

## 内容

arXiv:2611.35860v1 Announce Type: cross
Abstract: Image-conditioned diffusion policies inherit sensitivity to lighting through their visual encoders, so differences in the observed illumination can cause their predicted actions to vary even when the underlying task geometry is unchanged. Existing approaches primarily address such sensitivity by using augmentation or observation preprocessing, while the focus of equivariant robot policies has instead centered on achieving spatial equivariance. We introduce CARROT, a new diffusion policy whose vision encoder is equivariant to global luminance shifts and produces invariant spatial conditioning for action generation. This makes the conditional action distribution invariant to these shifts without modifying the denoiser or diffusion objective. We evaluate CARROT under progressively less idealized lighting changes, ranging from a controlled global luminance shift to spatially varying perturbations of illumination intensity, direction, color, and shadow, and finally a measured change in illumination intensity and direction on real robot hardware. In every shifted setting, CARROT achieves the highest task success rate among Diffusion Policy and augmentation, preprocessing, restoration, and point-cloud baselines, while matching the vanilla policy on clean observations. These results establish photometric equivariance as a principled architectural basis for illumination-robust policies.
