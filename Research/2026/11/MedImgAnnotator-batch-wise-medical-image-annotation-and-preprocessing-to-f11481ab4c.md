---
title: "MedImgAnnotator: batch wise medical image annotation and preprocessing tool"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22450"
tags: ["MedImgAnnotator", "标注工具", "医学影像"]
---

# MedImgAnnotator: batch wise medical image annotation and preprocessing tool

开源批量半自动医学影像标注工具，平均标注时间由206.5秒降至59秒，已被用于6412例肝脏MRI标注。

[阅读原文](https://arxiv.org/abs/2611.22450)

## 内容

arXiv:2611.22450v1 Announce Type: new
Abstract: The curation of large cohort datasets for developing deep learning models demands annotating or editing over the AI-predicted labels. However, openly available annotation tools are time-consuming, as they involve complex navigational steps and do not support batch processing. This study aimed to develop a simple, fast, semiautomated batch-annotation tool named MedImgAnnotator. The tool was created by integrating editing tools, image mask pair matching logic, preprocessing functions, object detection tool, and a plugin management system. Its performance was evaluated in terms of active annotation time and ease of use by the developer and 12 users using open-source MR and CT scans. Additionally, the tool had been used by the MICCAI 2026 CARE Challenge liver segmentation best performance winner to annotate liver masks from 6412 MRI volumes. The evaluation results showed that MedImgAnnotator reduced active annotation time from 206.5+/-32.87 (average active annotation time of openly available tools) seconds to 59 seconds. The Wilcoxon signed-rank test of 12 users evaluation results recorded P values of 0.032 and 0.008 for the active annotation time and higher ease of use rating metrics, respectively, indicating that the current tool significantly reduces annotation time and enhances ease of use. Moreover, the tool utilization for annotating different regions of interest from different modality scans and body regions shows its usability across modalities and areas of interest. MedImgAnnotator, which significantly reduces active annotation time for large imaging cohorts, is available as an executable file and as a Python script. Access link: https://ewunateassaye.github.io/developed-tools/medimgannotator.html
