---
title: "Physics-Informed Electromagnetic Modeling of Hardware-Impaired Reconfigurable Intelligent Surfaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40352"
tags: ["RIS", "物理信息神经网络", "电磁建模"]
---

# Physics-Informed Electromagnetic Modeling of Hardware-Impaired Reconfigurable Intelligent Surfaces

提出物理信息电磁建模方法，学习硬件损伤RIS的电场幅度图样，实现毫秒级推理。

[阅读原文](https://arxiv.org/abs/2611.40352)

## 内容

arXiv:2611.40352v1 Announce Type: new
Abstract: Hardware impairments in practical reconfigurable intelligent surfaces (RISs) may cause a significant difference between the actual electromagnetic reflection responses and those modeled based on ideal hardware assumptions, leading to deviations on channel modeling of RIS-assisted wireless systems. There has been approaches considering hardware impairments based on analytical formulations and statistical assumptions in modeling hardware-impaired RISs. However, it is difficult to identify which assumptions best represent a practical RIS. What is more, these models cannot capture various complex and coupled hardware impairments beyond those predefined analytical formulations. To address this issue, we propose a physics-informed electromagnetic modeling method with an embedded electromagnetic reflection forward model, which can learn the electric field magnitude patterns from hardware-impaired RISs. The method employs an ideal-state pretraining and impairment-aware fine-tuning strategy to separately learn actual RIS reflection behavior from physical mechanisms and data. Simulation results show that the proposed model achieves nice prediction with higher accuracy and faster convergence than those baselines. In addition, it maintains high accuracy with a small amount of training data and achieves millisecond-level inference. Besides, the predicted electric field magnitude pattern can be adopted to calculate the received power and the achievable rate, enabling accurate user rate prediction across representative hardware-impaired RIS-assisted communication scenarios.
