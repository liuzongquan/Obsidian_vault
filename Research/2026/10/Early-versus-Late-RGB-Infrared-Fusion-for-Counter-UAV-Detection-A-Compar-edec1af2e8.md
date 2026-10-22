---
title: "Early versus Late RGB-Infrared Fusion for Counter-UAV Detection: A Comparative Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29828"
tags: ["RGB-红外融合", "无人机检测", "早期融合"]
---

# Early versus Late RGB-Infrared Fusion for Counter-UAV Detection: A Comparative Study

对比可见光与红外在图像级早期融合和决策级后融合的反无人机检测效果，早期融合原始性能更优。

[阅读原文](https://arxiv.org/abs/2610.29828)

## 内容

arXiv:2610.29828v1 Announce Type: new
Abstract: This paper presents a novel strategy for UAV detection through visible (RGB) and infrared (IR) fusion, in order to improve accuracy and precision in harsh environments and weather conditions. In this research, two opposite approaches have been studied and implemented: the first concerns image-level (early) fusion, which merges two different spectra into a single image to which one detector is applied. On the other hand, the second approach, called decision-level (late) fusion, focuses on blending together the output bounding boxes of two different detection pipelines, aiming to create a common result that can be applied to both spectra simultaneously. Both strategies have been extensively tested in a dedicated environment, which included alternating low and high brightness scenes, different backgrounds (sky and ground), distances (5, 25 and 60 m), altitudes and zoom levels (1X, 2X and 4X). These tests allowed for the assessment of actual detection capabilities and system reliability in real-world applications. Furthermore, the two fusion strategies were evaluated and compared over a set of aligned images in order to highlight the better approach of the two. The results indicate that early fusion achieves better raw performance, since it incorporates the thermal information from the beginning of the training process. However, late fusion presents an innovative and useful detection workflow that can be applied in cases of sensor or frame misalignment. Both positive and negative aspects have also been pointed out and discussed, in order to give a more comprehensive overview. Finally, the paper outlines implementation considerations and practical recommendations based on operational priorities. Overall, the findings contribute to the research in RGB-IR fusion modalities, with the goal of enhancing UAV detection capabilities.
