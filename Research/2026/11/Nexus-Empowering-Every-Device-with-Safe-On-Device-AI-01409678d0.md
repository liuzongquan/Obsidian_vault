---
title: "Nexus: Empowering Every Device with Safe On-Device AI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36245"
tags: ["Nexus", "端侧部署", "内存适配"]
---

# Nexus: Empowering Every Device with Safe On-Device AI

提出Nexus端到端流程，为不同设备选择可安全运行的本地模型并在设备上实测。

[阅读原文](https://arxiv.org/abs/2611.36245)

## 内容

arXiv:2611.36245v1 Announce Type: cross
Abstract: Everyday devices such as phones, laptops and desktops can now run language models offline, but they are compute-constrained and typically have between 8 and 32 GB of memory, and a model that fits one device may not fit another. Choosing a model, a file format and a precision that together fit a given device is hard, and a poor choice could leave the device unrecoverable. Existing work improves single stages such as quantization or runtime speed, and tools that estimate memory fit never run the model. What is missing is an end-to-end path that checks safety before any ranking, delivers the chosen model, and measures it on the device. We build that path as Nexus and test it on one real phone, emulated small devices and a server: on the phone, a deployed model matched the server's pass or fail on 171 of 180 items, and every model marked safe on the devices loaded successfully. Code: https://github.com/qpiai/nexus
