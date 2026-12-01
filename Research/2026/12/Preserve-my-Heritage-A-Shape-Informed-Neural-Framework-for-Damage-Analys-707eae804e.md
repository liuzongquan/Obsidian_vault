---
title: "Preserve my Heritage: A Shape-Informed Neural Framework for Damage Analysis and Segmentation in Cultural Artifacts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39211"
tags: ["DASCH-Net", "文物损伤", "形状先验"]
---

# Preserve my Heritage: A Shape-Informed Neural Framework for Damage Analysis and Segmentation in Cultural Artifacts

提出DASCH-Net形状知情框架，从单张RGB图像分割文物表面损伤与缺失部位，并构建像素级标注数据集。

[阅读原文](https://arxiv.org/abs/2611.39211)

## 内容

arXiv:2611.39211v1 Announce Type: new
Abstract: Automated damage analysis of Cultural Heritage (CH) artifacts is critical for conservation, documentation, and digital reconstruction. However, damage often combines surface degradation with structural loss from missing parts, making its identification from single-view RGB images, the primary visual records in museum and archival collections, challenging. Missing parts alter an artifact's original geometry, while visual similarities among intact surfaces, degraded material, and exposed inner regions complicate damage identification. These challenges are intensified by the scarcity of pixel-level damage annotations. Thus, we propose DASCH-Net, a shape-informed neural framework for damage analysis and segmentation from a single RGB image. Our contributions are threefold: i) a hierarchical deep learning framework that integrates object-shape estimation with surface damage segmentation, using inferred missing regions to guide predictions and intermediate outputs for traceability; ii) a curated dataset of movable CH artifacts with pixel-level annotations distinguishing surface damage from missing parts; and iii) an empirical evaluation against state-of-the-art methods, demonstrating DASCH-Net's effectiveness in low-resource CH settings. Results show that conditioning damage prediction on estimated shape constrains it to geometrically plausible regions and enables identifying missing parts beyond directly visible evidence.
