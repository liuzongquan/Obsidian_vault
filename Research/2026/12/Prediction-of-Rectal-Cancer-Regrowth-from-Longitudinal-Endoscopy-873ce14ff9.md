---
title: "Prediction of Rectal Cancer Regrowth from Longitudinal Endoscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12855"
tags: ["直肠癌", "内镜", "纵向分类"]
---

# Prediction of Rectal Cancer Regrowth from Longitudinal Endoscopy

构建纵向内镜深度学习分类器，用Siamese Swin和时序交叉注意力提前识别直肠癌局部再生长，TREX在检测前6个月AUC为0.88。

[阅读原文](https://arxiv.org/abs/2605.12855)

## 内容

arXiv:2605.12855v2 Announce Type: replace
Abstract: Patients with locally advanced rectal cancer who show a complete or near complete response (CR) to total neoadjuvant therapy at the restaging examination have been shown to benefit from watch-and-wait (WW) surveillance. However, it is crucial to early detect local tumor regrowth (LR) from follow-up exams to prevent distant metastases. Hence, we developed a longitudinal deep learning classifier that uses pairs of endoscopic images acquired at various follow-up intervals and the restaging images to distinguish CR from LR. Our approach overcomes the practical difficulty of aligning endoscopic scans acquired with long temporal gaps by using Siamese Swin encoders to extract features. We studied three approaches to integrate these features, a Siamese Swin Transformer with Dual Cross-Attention (SSDCA), simple concatenation (CAT), and temporally-aware bidirectional cross attention (TREX), and compared them against multiple baseline methods. We evaluated the models using patient-level, stratified five-fold cross-validation on 2,266 images from 194 patients. At clinical detection, TREX, SSDCA, and CAT performed comparably (AUC 0.90-0.92). At 3 and 6 months before clinical detection, TREX achieved an AUC of 0.88 at both timepoints, exceeding all other models at 6 months prior to clinical detection (AUC 0.69-0.83; $p \leq 0.038$). Clinical validation via a surgeon survey showed that TREX matched clinician-level overall accuracy (TREX: 86.21% versus clinicians: 87.84% $\pm$ 1.29%), with higher specificity (100% vs. 95.3%) but lower sensitivity (70.4% vs. 79.3%). Our results indicate that combining longitudinal and temporal information even from temporally distant follow-ups may improve surveillance and early identification of rectal cancer regrowth.
