---
title: "Points, Not Pixels: Keypoints, Masks and Oblique Geometry for Floating-Roof Tank Fill Estimation from Overhead Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27624"
tags: ["浮顶罐", "关键点检测", "SynTank-25k"]
---

# Points, Not Pixels: Keypoints, Masks and Oblique Geometry for Floating-Roof Tank Fill Estimation from Overhead Imagery

用亚像素关键点与仿射阴影模型从俯视影像估计浮顶罐液位，并发布SynTank-25k。

[阅读原文](https://arxiv.org/abs/2611.27624)

## 内容

arXiv:2611.27624v2 Announce Type: replace
Abstract: The floating roof of an oil storage tank rests on the stored liquid, so its depth below the rim indicates how full the tank is. In optical overhead imagery, this depth appears as a narrow shadow cast by the rim onto the roof. Measuring the shadow is difficult, and nadir-based height conversions err in oblique views. We predict sub-pixel keypoints on the rim and shadow boundaries and use an affine shadow model to estimate roof depth. We introduce SynTank-25k, with 24,987 physically based renders and exact roof, shadow and camera geometry. On the synthetic test set, the keypoint pipeline has $27\%$ lower error in estimated roof state under the affine estimator than a segmentation pipeline matched in backbone, input size and crop. The gap is largest for shadows narrower than $6\text{ px}$ in the synthetic images, where ground-truth masks converted by region fitting also have higher error than learned keypoints. On wide shadows, the observed difference is small. At $60^\circ$--$65^\circ$ camera elevation, the affine estimator has one twelfth of the nadir formula's error using the same predicted keypoints. On NAIP, a detector trained only on SynTank-25k finds $93\%$ of floating-roof test tanks but produces more false positives than the real-trained detector. Of 6,558 tank crops, about half pass geometric and estimator-agreement checks. Data and code are available at https://doi.org/10.5281/zenodo.24395104 and https://github.com/Shahid0208/pt-not-pix-fill-tank.
