---
title: "Feasibility of Multifrequency Neural Network-Based Wave Inversion in Ultrasound Time-Harmonic Elastography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27792"
tags: ["弹性成像", "波反演", "超声"]
---

# Feasibility of Multifrequency Neural Network-Based Wave Inversion in Ultrasound Time-Harmonic Elastography

将多频神经网络波反演MF-ElastoNet迁移到超声谐波弹性成像，体模与在体肝脏测试和k-MDEV平均偏差为-0.02 m/s。

[阅读原文](https://arxiv.org/abs/2611.27792)

## 内容

arXiv:2611.27792v1 Announce Type: cross
Abstract: Ultrasound time-harmonic elastography (THE) is a non-invasive imaging technique that measures soft-tissue stiffness. Relying on the same principle of time-harmonic shear wave excitation as established magnetic resonance elastography (MRE), THE offers full field-of-view stiffness mapping at short acquisition times and sub-second temporal resolution across organs. However, reconstruction of shear wave speed maps from acquired tissue wavefields remains challenging due to speckle noise and sparse spatial coverage of the lateral component.
Deep learning methods have shown promising results for image reconstruction in transient-based ultrasound elastography modalities but remain unexplored in THE. In MRE, MF-ElastoNet, a 2D multifrequency neural network-based wave reconstruction method trained on synthetic physics-based wave data, has shown high generalizability across dynamic ranges and resolutions.
We investigated the potential of a multifrequency neural network-based wave inversion for THE, by performing a first feasibility analysis. To this end, we adapted the processing pipeline of MF-ElastoNet from MRE to THE. We tested our approach on THE acquired phantom data from the algorithms for mapping elastic modulus Challenge, as well as on in vivo liver THE in 4 healthy volunteers and 14 patients with focal liver lesions, including benign focal nodular hyperplasia, and malignant hepatocellular carcinoma and adenocarcinoma. MF-ElastoNet was successfully adapted to THE with in vivo liver testing. Compared with k-MDEV, the state-of-the-art wave inversion method for THE, Bland-Altman analysis showed a mean bias of -0.02 m/s (95% limits of agreement: -0.36 to 0.33 m/s).
