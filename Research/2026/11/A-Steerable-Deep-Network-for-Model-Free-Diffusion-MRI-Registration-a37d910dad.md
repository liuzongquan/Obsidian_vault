---
title: "A Steerable Deep Network for Model-Free Diffusion MRI Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2501.04794"
tags: ["dMRI配准", "SE(3)等变", "医学影像"]
---

# A Steerable Deep Network for Model-Free Diffusion MRI Registration

提出SE(3)等变U-Net框架，在原始扩散MRI信号空间直接做无模型非刚性配准，优于ANTs SyN等方法。

[阅读原文](https://arxiv.org/abs/2501.04794)

## 内容

arXiv:2501.04794v3 Announce Type: replace-cross
Abstract: Nonrigid registration is vital to medical image analysis but remains challenging for diffusion MRI (dMRI) due to its high-dimensional, spatio-angular dependence. We present a novel, geometric deep learning framework for model-free, nonrigid registration of raw dMRI data. We formulate registration in the native spatio-angular acquisition space under the joint action of 3D roto-translations, $\mathrm{SE}(3)$. Central to our framework is the equivalence between equivariant spatio-angular convolutions and 3D steerable convolutions on spherical-harmonic coefficient fields, which we exploit to construct an $\mathrm{SE}(3)$-equivariant U-Net. A by-product of this design choice is freedom from having to augment the data with roto-translated versions of itself. We also formulate a maximum mean discrepancy (MMD) loss between water-displacement distributions, evaluated in Fourier space as a weighted sum of squared signal differences, and extend it with a local contrast correction that reduces to a local correlation. In controlled comparisons, including a known deformation of real tissue, the raw signal yields markedly more accurate alignment than fractional anisotropy under the same optimizer. On held-out HCP subjects and on a held-out clinical-grade cohort (AOMIC) from a different scanner, our method improves anatomical overlap over ANTs SyN on fractional anisotropy, mrregister on fODFs, DDMReg and SynthMorph, without estimating any derived representation, and the steerable network matches a conventional U-Net with fewer parameters while being unaffected by grid rotations of its inputs. This work establishes a foundation for data-driven, geometry-aware dMRI registration directly in the acquisition space.
