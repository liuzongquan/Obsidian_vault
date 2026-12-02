---
title: "Fast Fourier Convolutional GAN for 30 m Clear-Sky Land Surface Temperature Gap-Free Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.22734"
tags: ["地表温度", "傅里叶卷积", "SAR引导"]
---

# Fast Fourier Convolutional GAN for 30 m Clear-Sky Land Surface Temperature Gap-Free Reconstruction

用快速傅里叶卷积GAN结合卫星与SAR数据重建30米无云地表温度，重建像素RMSE中位数1.34K，可处理70%以上云缺失。

[阅读原文](https://arxiv.org/abs/2607.22734)

## 内容

arXiv:2607.22734v2 Announce Type: replace
Abstract: Satellite-derived Land Surface Temperature (LST) provides spatially comprehensive data that ground stations cannot match. However, its utility is frequently limited by severe data gaps due to the presence of clouds. As LST is essential for understanding land-atmosphere interactions, numerous methods have been proposed to address this challenge. Yet, the development of a scalable and adaptable pipeline for generating gap-free LST datasets and reconstructing cloud-contaminated pixels remains challenging. Moreover, the reconstruction of extensive missing regions in fine-spatial-resolution observations is particularly difficult. To address this challenge, we propose a Multimodal Fast Fourier Convolutional GAN for reconstructing cloud-contaminated pixels in fine-resolution (30 m) Landsat imagery to generate gap-free clear-sky LST products. The method leverages Fast Fourier Convolution to enable a global receptive field across the image, and is guided by a stack of data consisting of satellite observations and Synthetic Aperture Radar (SAR) data. Across all LST quantiles, the interquartile range of scene-averaged RMSE (computed over reconstructed pixels) is consistently between 0.8 K and 1.8 K. Applied without retraining to an independent region in western Germany, the corresponding interquartile range shifted only moderately to between 1.1 K and 2.2 K, and the median RMSE increased from 1.34 K to 1.58 K. The proposed approach enables the recovery of extensive missing regions, including scenes with more than 70 % cloud-induced gaps, while relying on auxiliary data that are readily available at a near-global scale.
