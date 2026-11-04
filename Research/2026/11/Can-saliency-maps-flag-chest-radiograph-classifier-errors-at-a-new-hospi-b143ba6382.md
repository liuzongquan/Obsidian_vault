---
title: "Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05011"
tags: ["显著性图", "胸片分类", "外部验证"]
---

# Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study

在两家外部医院验证显著性图，几乎不能超出模型置信度额外发现分类错误。

[阅读原文](https://arxiv.org/abs/2611.05011)

## 内容

arXiv:2611.05011v1 Announce Type: new
Abstract: Saliency maps are offered as a safeguard for medical image classifiers, but whether they reveal individual errors at a new hospital remains largely untested. We trained a convolutional network and a vision transformer on NIH ChestX-ray14 and evaluated 303,768 decisions per model at the training hospital and at two external sites, in the USA and Vietnam, with radiologist-consensus labels. We scored each explanation by its anatomical enrichment, the area-normalized concentration of attribution in a segmented thoracic region, and tested whether it detects errors beyond the model's confidence. Grad-CAM localized findings less often than radiologists (hit rate at most 0.575 versus 0.888). Adding enrichment to a confidence-based error detector calibrated at the training hospital never raised its area under the curve by more than 0.011, and for the convolutional network the relation between enrichment and correctness reversed between hospitals, degrading the transferred detector. Model confidence, not saliency, should anchor deployment monitoring.
