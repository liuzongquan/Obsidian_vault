---
title: "TRACE: Topological Representations for Anomaly detection through Contrastive Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21548"
tags: ["TRACE", "图对比学习", "入侵检测"]
---

# TRACE: Topological Representations for Anomaly detection through Contrastive Embeddings

提出拓扑感知图对比学习框架TRACE，仅用良性图训练做入侵检测，StreamSpot与Unicorn Wget上F1领先基线。

[阅读原文](https://arxiv.org/abs/2611.21548)

## 内容

arXiv:2611.21548v1 Announce Type: cross
Abstract: Intrusion detectors must recognize evolving malicious behavior even when confirmed attack labels are scarce or incomplete. We present TRACE, a topology-aware graph contrastive learning framework for label-efficient intrusion detection. TRACE learns from benign system-activity graphs by combining message-passing and topological representations, then assigns anomaly scores in the same projected embedding space optimized by the contrastive objective. This design captures both local interactions and graph-scale structural deviations without using attack labels during representation learning. A labeled validation set containing benign and malicious graphs is used only to calibrate the anomaly threshold. We evaluate TRACE on StreamSpot, GraSec-IoT, and Unicorn Wget against a supervised graph neural network and the benign-only GraphCL baseline. TRACE obtains F1 scores of 0.923, 0.790, and 0.583, respectively. Compared with GraphCL, this is higher on StreamSpot (0.450) and Unicorn Wget (0.203), but lower on GraSec-IoT (0.975). The supervised model leads on StreamSpot and GraSec-IoT, whereas TRACE has the highest F1 on Unicorn Wget. The mixed results show that topology-aware benign-only learning can improve detection in some graph settings but does not provide a uniform advantage.
