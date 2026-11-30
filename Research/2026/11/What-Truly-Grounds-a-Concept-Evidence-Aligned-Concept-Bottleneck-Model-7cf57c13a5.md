---
title: "What Truly Grounds a Concept? Evidence-Aligned Concept Bottleneck Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37635"
tags: ["EA-CBM", "概念瓶颈", "证据对齐"]
---

# What Truly Grounds a Concept? Evidence-Aligned Concept Bottleneck Model

提出EA-CBM证据对齐概念瓶颈模型，用空间证据图对齐概念区域，提升概念可信度。

[阅读原文](https://arxiv.org/abs/2611.37635)

## 内容

arXiv:2611.37635v1 Announce Type: new
Abstract: Concept Bottleneck Models (CBMs) route classifications through human-readable concepts, enabling inspection of classifier decisions. Yet correct concept predictions can rely on co-occurring parts or context rather than the intended visual evidence. We introduce EA-CBM (Evidence-Aligned Concept Bottleneck Model), which averages one spatial evidence map per concept into the bottleneck used for classification. Region-filter matching and spatial concept grounding align these maps with annotated regions. Matched regional perturbations encourage larger response drops under target-region removal than under control-region removal, while limiting control-induced changes. Region annotations are used only during training; inference requires the image alone. Across six datasets with concept-region annotations, EA-CBM achieves the highest concept mAP and Concept Trustworthiness Score (CTS) among twelve CBM baselines, improving CTS over each dataset's strongest method by 8.6 to 42.2 percentage points. Classification accuracy remains competitive with concept-supervised CBMs. With concept labels and masks on only 5% of training images and class supervision elsewhere, EA-CBM surpasses every baseline in CTS on all six datasets with regions.
