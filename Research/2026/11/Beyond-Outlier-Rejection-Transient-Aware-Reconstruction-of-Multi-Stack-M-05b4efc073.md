---
title: "Beyond Outlier Rejection: Transient-Aware Reconstruction of Multi-Stack MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28184"
tags: ["MRI重建", "瞬态分解", "SVRTK"]
---

# Beyond Outlier Rejection: Transient-Aware Reconstruction of Multi-Stack MRI

提出分析-合成分解重建多堆栈MRI，分离瞬态变化与静态解剖，在子宫、前列腺与胎儿MRI上优于SVRTK与NeSVoR。

[阅读原文](https://arxiv.org/abs/2611.28184)

## 内容

arXiv:2611.28184v1 Announce Type: cross
Abstract: Clinical MRI typically acquires the organ of interest as consecutive stacks of 2D slices in different orientations. Reconstruction methods such as SVRTK and NeSVoR fuse them into one volume and down-weight what does not fit, although in living tissue the change during the scan is often the signal itself and can contain clinically relevant physiological information, such as fetal motion and uterine contraction. We propose an analysis-by-synthesis decomposition that explains every acquired voxel through its exact acquisition geometry as a static anatomy shared by all stacks, a rigid and smooth non-rigid motion per stack, and a sparse transient field per stack for changes during one acquisition only. A robust reweighting keeps such changes out of the anatomy. The model is fitted per subject without training data, with one configuration for all datasets. On a digital phantom with known ground truth, static changes are kept entirely in the anatomy, and the transient field of the stack that saw a transient recovers 68% of it at 12mm radius. From identical inputs, the anatomy predicts held-out stacks better than SVRTK and NeSVoR on uterine (NCC 0.897 against 0.874 and 0.863, 123 patients) and on prostate MRI from unseen sites and scanners (0.847 against 0.795 and 0.757, 85 patients), and on fetal brain MRI as well as SVRTK and better than NeSVoR (0.771 against 0.763 and 0.747, 83 fetuses). The transient fields flag corrupted fetal slices with an AUROC of 0.94 against expert raters. As the input of a frozen anomaly detector trained on healthy subjects only, the anatomy localizes radiologist-delineated uterine lesions better than the SVRTK and NeSVoR volumes (AUROC 0.76 against 0.71 and 0.71, 37 patients).
