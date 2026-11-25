---
title: "AeroLLE: Nighttime Aerial Image Enhancement with Generated Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00702"
tags: ["AeroLLE", "夜间航拍增强", "AeroNight"]
---

# AeroLLE: Nighttime Aerial Image Enhancement with Generated Supervision

发布夜间航拍配对数据集AeroNight并提出AeroLLE两阶段框架，255K参数下测试集PSNR最高并降低85.4% FLOPs。

[阅读原文](https://arxiv.org/abs/2608.00702)

## 内容

arXiv:2608.00702v2 Announce Type: replace
Abstract: Nighttime aerial image enhancement is constrained by the scarcity of aligned normal-light targets. Acquiring such targets from moving UAVs is difficult, and simple darkening of daytime images underrepresents the sensor noise, localized lighting, and uneven exposure of real nighttime captures. Generating normal-light references from real nighttime observations offers a practical way to fill this supervision gap. AeroNight pairs 1,200 real nighttime aerial RGB images with generated references selected through manual screening, preserving real imaging degradation in the inputs. This setting motivates AeroLLE, a lightweight two-stage framework whose context-aware Base Enhancer combines local processing with scene-level frequency information to recover visibility. Spatially Adaptive Exposure-Color Calibration (SAECC) then refines the base prediction through bounded low-resolution RGB gain and bias fields. AeroLLE achieves the highest PSNR and SSIM among the evaluated methods on both held-out test sets, reaching 17.62/17.89 dB PSNR and 0.5190/0.4964 SSIM on Test 1/Test 2, respectively. The model uses 255.24K parameters and 2.47G FLOPs, reducing FLOPs by 85.4\% relative to Multinex and improving PSNR by 1.56 dB on Test 2. AeroNight provides the first benchmark for pseudo-supervised nighttime aerial enhancement, and AeroLLE shows that generated references can support compact enhancement models.
