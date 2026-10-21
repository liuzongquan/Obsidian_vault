---
title: "Learning from Automatic 3D Gaussian Splatting Edits for Online Bayesian Scene Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28490"
tags: ["3DGS", "场景变化检测", "贝叶斯"]
---

# Learning from Automatic 3D Gaussian Splatting Edits for Online Bayesian Scene Change Detection

从3DGS自动编辑学习离线证据模型，用贝叶斯融合实现在线场景变化检测。

[阅读原文](https://arxiv.org/abs/2610.28490)

## 内容

arXiv:2610.28490v1 Announce Type: new
Abstract: Online scene change detection requires integrating incoming observations to determine which regions have changed relative to a reference scene. We update change beliefs as new images arrive using generalised Bayesian evidence fusion. However, the prior probability of change and evidence models are unknown beforehand, and numerical Bayesian inference can be costly. We address these challenges by learning offline from automatic edits to a reference 3D Gaussian Splatting (3DGS) model. These edits generate labelled training views without manual annotations. Together with unchanged reference observations, they provide supervision for learning scene-specific evidence models and estimating the effective pixel prior and response statistics. Online prediction combines current evidence with historical support, while closed-form local Bayes factors, parameterized by the learned response statistics, update an accumulated 3D Gaussian field. Object-guided refinement produces the final change masks. Our method achieves state-of-the-art accuracy on PASLCD and CCS3D, with $67.64\%$ and $75.82\%$ mIoU, respectively. On PASLCD, the complete pipeline runs at $17.2$\,FPS over complete query sequences, the fastest among the evaluated online methods.
