---
title: "VeriOrigin: A Proactive Image Protection Framework for Provenance, Tamper Localization, and Lossless Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30523"
tags: ["VeriOrigin", "图像水印", "篡改定位"]
---

# VeriOrigin: A Proactive Image Protection Framework for Provenance, Tamper Localization, and Lossless Recovery

提出VeriOrigin主动图像保护框架，结合可逆水印实现来源验证、篡改定位与无损恢复。

[阅读原文](https://arxiv.org/abs/2611.30523)

## 内容

arXiv:2611.30523v1 Announce Type: new
Abstract: Versatile watermarking, which seamlessly integrates provenance and tamper detection, has recently attracted widespread attention. In this paper, we propose \textbf{VeriOrigin}, a comprehensive and unified image protection framework that not only robustly achieves provenance and highly precise tamper localization under various complex distortions, but also guarantees perfect recovery of the original cover in lossless channels. To realize this framework, we depart from conventional flow based architectures. Instead, we design \textbf{XOnet}, a CNN based invertible encoder. XOnet comprises two standard CNN based watermarking sub networks, Xnet and Onet, which achieve reversibility through cross residual prediction. Based on XOnet, we train the proactive protection scheme via a two stage strategy: first optimizing the watermarking branch, followed by the tamper localization branch. During inference, the cover image undergoes sequential watermarking and tamper residual embedding. Extensive experimental results on four datasets demonstrate that VeriOrigin achieves precise tamper localization and strong robustness, while guaranteeing lossless cover recovery for integrity authentication. Project page is available at https://veriorigin.github.io/
