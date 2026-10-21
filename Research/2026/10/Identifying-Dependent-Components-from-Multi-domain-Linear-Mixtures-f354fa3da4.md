---
title: "Identifying Dependent Components from Multi-domain Linear Mixtures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28330"
tags: ["MuDo-CoM", "多域数据", "成分识别"]
---

# Identifying Dependent Components from Multi-domain Linear Mixtures

研究依赖隐成分的多域线性混合模型，证明域变化充分时仅凭二阶统计即可辨识隐变量与混合函数，提出推广联合对角的MuDo-CoM并在fMRI数据上验证。

[阅读原文](https://arxiv.org/abs/2610.28330)

## 内容

arXiv:2610.28330v1 Announce Type: cross
Abstract: We study a linear mixing model with dependent latent components, assuming multiple data domains. Most existing models assume that the components are independent or at least uncorrelated, in line with independent component analysis (ICA). Some recent work allows for dependent components, but then makes specific assumptions such as parametric forms of dependencies, multi-view settings, or interventions, or does not recover the individual components. In contrast, we consider a multi-domain setting in which domains differ through domain-specific scalings of the components, while the distribution of the underlying latent components is the same across domains. This approach can model data collected, for example, from different sensors measuring the same process, different laboratories conducting the same experiment, different experimental conditions, or different subjects that might differ in biological or physiological factors. We show that, under sufficient domain variability, latent variables and mixing functions can be identified from second-order statistics alone. We propose the Multi-Domain Covariance Matching (MuDo-CoM) algorithm that generalizes previous methods of joint diagonalization. MuDo-CoM is validated on simulated data and a real-world fMRI dataset.
