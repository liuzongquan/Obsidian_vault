---
title: "Semantic Landmark Detection in Chest Radiograph"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40091"
tags: ["胸片地标", "132个地标", "RAD-DINO"]
---

# Semantic Landmark Detection in Chest Radiograph

整理132个胸片解剖地标并发布双读金标，验证分割监督可提升地标检测。

[阅读原文](https://arxiv.org/abs/2611.40091)

## 内容

arXiv:2611.40091v1 Announce Type: new
Abstract: Quantitative chest radiograph (CXR) readouts such as the cardio-thoracic ratio, costophrenic angles or device-tip positions are defined by anatomical landmarks, yet there currently is no agreed set of named CXR landmarks and no annotated reference to evaluate them. We compile a list of 317 candidate landmarks from the clinical literature, each defined by a geometric rule on anatomy masks. Two reviewers with a medical background curate it independently, followed by a board-certified radiologist deciding the final taxonomy of 132 landmarks. Projecting the rules onto the masks of CT-derived PAXRay++ yields silver training labels for automated keypoint prediction. We release a double-read gold set on real CXRs with per-landmark inter-reader tolerances. Since every landmark is typically defined by the interplay of anatomical structures, we investigate whether segmentation and landmark detection should be learned together. Under a shared RAD-DINO encoder, adding mask supervision to a heatmap detector improves landmark OKS-AP by 0.7 [0.5, 0.9] at a segmentation cost of 0.7 AP, whereas instance-first joint models (Mask R-CNN, query-based) fall below the landmark-only detector. On real CXRs, direct prediction exceeds rules on predicted masks by 6.8 [2.5, 10.2] OKS-AP, and diagnostic criteria measured on the landmarks exceed the same criteria on CXAS masks by 0.08-0.45 mean AUROC.
