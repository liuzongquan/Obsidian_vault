---
title: "Confidence-driven adaptive semantic transmission for task-oriented communication"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11132"
tags: ["语义传输", "边缘计算", "自适应"]
---

# Confidence-driven adaptive semantic transmission for task-oriented communication

提出置信度驱动自适应传输，按边缘分类置信度选择文本、压缩ROI或原始ROI传输以平衡带宽与准确率。

[阅读原文](https://arxiv.org/abs/2611.11132)

## 内容

arXiv:2611.11132v1 Announce Type: cross
Abstract: Image-based remote monitoring over wireless networks faces a trade-off between communication cost and classification reliability. Transmitting complete images is communication-intensive, whereas relying solely on lightweight edge classifiers may compromise accuracy. To address this challenge, we propose Confidence-Driven Adaptation (CDA) for image transmission and classification. An edge device (ED) captures images and applies a lightweight classifier before transmission to a remote server. Based on its classification confidence, the ED selects among three transmission modes with varying levels of information: a short text string reporting its predicted class when confidence is high, a compressed Region of Interest (ROI) at intermediate confidence levels, or an uncompressed ROI when confidence is low. The server accepts the predicted class directly in the first case and performs classification using a more powerful classifier in the other two cases. Numerical evaluations under bandwidth-limited, lossy links and latency-constrained settings demonstrate that CDA achieves high task accuracy at the receiver compared with non-adaptive baselines that transmit only the edge-classifier outcome or the uncompressed ROI.
