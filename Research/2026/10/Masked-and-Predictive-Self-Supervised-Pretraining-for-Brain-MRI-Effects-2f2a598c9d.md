---
title: "Masked and Predictive Self-Supervised Pretraining for Brain MRI: Effects of Objective Design on Disease Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.13315"
tags: ["脑MRI", "自监督学习", "MAE-JEPA"]
---

# Masked and Predictive Self-Supervised Pretraining for Brain MRI: Effects of Objective Design on Disease Detection

对比MAE与JEPA在脑MRI疾病检测中的预训练效果，发现目标函数需与下游任务匹配。

[阅读原文](https://arxiv.org/abs/2606.13315)

## 内容

arXiv:2606.13315v2 Announce Type: replace
Abstract: MRI self-supervised learning (SSL) has largely emphasized segmentation and dense prediction, while controlled studies of how alternative pretraining objectives shape transferable representations for MRI-based disease detection remain limited. We compare reconstruction-based Masked Autoencoders (MAE) and latent-predictive Joint Embedding Predictive Architectures (JEPA) for 3D structural MRI. We further introduce a spectral-domain reconstruction loss for MAE to promote sensitivity to fine-grained anatomical structure and integrate variance-covariance regularization (VCR) into JEPA to encourage broader, less redundant latent representations. Models are pretrained on heterogeneous MRI datasets using individual single-contrast inputs. Across seven dataset-task settings spanning four clinical problem domains, downstream transfer depends on both the pretraining paradigm and how the representational bias induced by a specific objective aligns with the downstream task. Spectral regularization provides its clearest gains for Alzheimer's disease classification and tumor grading, while its benefit is smaller for NC vs. MCI and ASD. VCR yields its strongest improvements when discrimination appears to involve multiple sources of structural variation. Overall, MAE-based pretraining generally outperforms baseline JEPA, with SL-MAE providing the strongest gains in several disease-detection settings. Representation analyses show that fine-tuning reorganizes learned representations in an objective-, depth-, and task-dependent manner. VCR-JEPA maintains broader effective dimensionality across depth and greater cross-task representational alignment than baseline JEPA. We publicly release subject-level pretraining and downstream evaluation splits.
