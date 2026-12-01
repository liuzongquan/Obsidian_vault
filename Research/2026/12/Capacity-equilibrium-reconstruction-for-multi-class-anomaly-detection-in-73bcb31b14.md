---
title: "Capacity-equilibrium reconstruction for multi-class anomaly detection in image-based inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39483"
tags: ["CER", "多类异常检测", "容量均衡"]
---

# Capacity-equilibrium reconstruction for multi-class anomaly detection in image-based inspection

提出容量均衡重建CER，用远端上下文注意力和逐层容量补偿平衡正常重建保真与异常敏感，在三个数据集上AUROC最高。

[阅读原文](https://arxiv.org/abs/2611.39483)

## 内容

arXiv:2611.39483v1 Announce Type: new
Abstract: Multi-class unsupervised anomaly detection methods are trained only on normal samples and cover multiple products simultaneously with a single model. Such methods are particularly useful in industrial non-destructive testing where defect samples are scarce. Currently, multi-class anomaly detection based on feature reconstruction achieves the best performance. However, existing methods only evaluate the model performance based on the final detection accuracy, without analyzing the impact of decoder modifications on the reconstruction of normal and abnormal samples. In this paper, the effect of decoder capacity on detection performance is decomposed into two measurable quantities: reconstruction fidelity on normal images and anomaly sensitivity on abnormal images. When the within-population dispersion is fixed, the image-level AUROC monotonically increases with the sum of these two quantities. This is the capacity-equilibrium principle proposed in this paper. The Capacity-Equilibrium Reconstruction (CER) method uses Distant-Context Attention to improve sensitivity, Layer-wise Capacity Compensation to improve fidelity, and Sample-wise Hard-region Mining to balance the training of different samples. CER achieves the highest image-level AUROC on Uni-Medical, MVTec-AD, and VisA.
