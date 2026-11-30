---
title: "Mitral-AIM: Interval-Aware Anatomy-Motion Learning for Mitral Regurgitation Detection from B-Mode 4D TEE"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37451"
tags: ["Mitral-AIM", "二尖瓣反流", "4D TEE"]
---

# Mitral-AIM: Interval-Aware Anatomy-Motion Learning for Mitral Regurgitation Detection from B-Mode 4D TEE

提出Mitral-AIM，从B模式4D经食管超声直接检测二尖瓣反流，无需多普勒输入。

[阅读原文](https://arxiv.org/abs/2611.37451)

## 内容

arXiv:2611.37451v1 Announce Type: new
Abstract: Mitral regurgitation (MR) results from incomplete mitral valve closure during systole and is associated with heart failure and increased mortality. MR assessment typically relies on Doppler measurements of regurgitant flow. However, accurate acquisition and interpretation of these measurements require substantial clinical expertise. Therefore, we present Mitral-AIM, to our knowledge the first deep learning framework to detect clinically significant MR directly from B-mode four-dimensional transesophageal echocardiography (4D TEE) sequences without Doppler input. The mitral valve occupies a small portion of each 4D TEE frame, temporal changes between consecutive frames are subtle, and systole is particularly informative for MR detection. To address these challenges, Mitral-AIM combines (i) local-global anatomical encoding to capture local detail and global context; (ii) inter-volume motion encoding to independently extract motion cues from frame-to-frame intensity changes; and (iii) interval-based temporal weighting to learn diagnostically informative intervals. Mitral-AIM is trained using only patient-level diagnostic labels, without valve segmentation or cardiac-phase annotations. Experiments on a privately collected dataset showed that Mitral-AIM achieved the highest patient-level AUROC among the evaluated methods ($76.7\pm1.9\%$), 4.4 percentage points above the best baseline. Further analyses demonstrated that the learned temporal weighting aligned with systole and highlighted intervals important for diagnostic performance. Representation analysis further revealed that both local and global anatomical features captured variation across cardiac phases. The source code will be available at https://github.com/SDH-Lab/Mitral-AIM.
