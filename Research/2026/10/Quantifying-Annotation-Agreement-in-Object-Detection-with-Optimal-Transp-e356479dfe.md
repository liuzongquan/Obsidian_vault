---
title: "Quantifying Annotation Agreement in Object Detection with Optimal Transport"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19912"
tags: ["目标检测", "标注一致性", "最优传输"]
---

# Quantifying Annotation Agreement in Object Detection with Optimal Transport

用最优传输度量目标检测标注间一致性，避免边界框重叠二值化，可区分阈值指标无法区分的标注对。

[阅读原文](https://arxiv.org/abs/2610.19912)

## 内容

arXiv:2610.19912v1 Announce Type: new
Abstract: Reliable validation of machine learning models is a crucial step in designing robust and trustworthy systems. Yet validation relies on annotated test sets treated as ground truth, even though annotations can be noisy or ambiguous. In object detection, sources may disagree on object presence, box location, or class label. Standard agreement metrics usually binarize box overlap before computing a summary score, obscuring the degree and structure of disagreement between annotation sets. Here, we study an Optimal Transport (OT)-based metric for measuring agreement between object detection annotations. Instead of binarizing bounding box overlap, this metric assigns graded costs to matched and unmatched labeled boxes. Through theoretical analysis and experiments on real and synthetically perturbed annotations, we show that OT captures graded changes in agreement and distinguishes annotation pairs that thresholded metrics score identically. Our results suggest that OT provides a richer measure of annotation agreement in object detection, especially for domains with many small or ambiguous objects. Such agreement estimates can support more reliable validation when labels are noisy or conflicting.
