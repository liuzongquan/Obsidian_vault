---
title: "Distortion-Corrected Diffusion MRI Using Rotated-View EPI and Joint Field-Map/Image Estimation with Gaussian Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31521"
tags: ["扩散MRI", "高斯原语", "EPI校正"]
---

# Distortion-Corrected Diffusion MRI Using Rotated-View EPI and Joint Field-Map/Image Estimation with Gaussian Primitives

用高斯原语联合估计B0场、无畸变图像与逐次相位，结合旋转视图EPI，在活体脑扩散EPI上脑边界一致性最优。

[阅读原文](https://arxiv.org/abs/2606.31521)

## 内容

arXiv:2606.31521v2 Announce Type: replace-cross
Abstract: Echo planar imaging (EPI) is the standard acquisition technique for diffusion and functional neuroimaging, enabling rapid imaging but suffering from geometric distortions caused by B0 field inhomogeneities. Existing correction methods first reconstruct distorted images using parallel imaging, then estimate the B0 field and correct the distortion in the image domain. In this sequential process, reconstruction artifacts at high acceleration factors and low SNR at high diffusion b-values degrade B0 estimation and limit the overall correction quality. We propose a physics-informed framework that jointly estimates the B0 field, the distortion-free image, and the shot-to-shot phase directly from k-space data, without depending on an intermediate parallel-imaging reconstruction. All three are represented as superpositions of Gaussian primitives embedded within an EPI forward model; the explicit, continuous parameterization captures both smooth regions and tissue boundaries and is evaluated on rotated sampling grids without resampling. The diffusion-weighted image is modeled as real and non-negative, with the image phase absorbed into a per-shot phase factor. Acquiring the blip-up/blip-down data at several phase-encoding orientations, the rotated-view principle of PROPELLER applied to full-FOV single-shot EPI, distributes distortions across orientations, improving point spread function isotropy and providing stronger constraints for B0 estimation. On in vivo brain diffusion EPI at R=4 and 5, the proposed method attains the closest brain-boundary agreement with a distortion-free structural reference, with the largest improvement over sequential methods at high b-value.
