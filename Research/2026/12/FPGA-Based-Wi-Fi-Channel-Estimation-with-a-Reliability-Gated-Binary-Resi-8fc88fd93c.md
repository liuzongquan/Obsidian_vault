---
title: "FPGA-Based Wi-Fi Channel Estimation with a Reliability-Gated Binary Residual Network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38734"
tags: ["Wi-Fi信道估计", "FPGA", "二值网络"]
---

# FPGA-Based Wi-Fi Channel Estimation with a Reliability-Gated Binary Residual Network

提出RG-BRN二值残差网络与FPGA引擎，用于Wi-Fi信道估计，NMSE较openwifi平滑器低6.2dB并减少包错误。

[阅读原文](https://arxiv.org/abs/2611.38734)

## 内容

arXiv:2611.38734v1 Announce Type: cross
Abstract: Wi-Fi receivers rely on accurate channel estimates to equalize received symbols and reduce the packet error rate (PER). A learned estimator must deliver these estimates within microseconds while fitting within the receiver's logic budget. We present RG-BRN, a reliability-gated binary residual network whose 14-convolution body takes no signal-to-noise-ratio (SNR) input while a closed-form SNR proxy gates its correction, and a channel-first field-programmable gate array (FPGA) engine storing each position's feature channels in one word. On 802.11n Model B, RG-BRN reaches -22.57 dB normalized mean-square error (NMSE) power-averaged over 0-40 dB, 6.2 dB below the openwifi smoother and within 0.2 dB of covariance-fitted linear minimum mean-square-error (LMMSE) estimation. Where the openwifi receiver estimator's simulated PER is 10-90%, RG-BRN cuts its packet errors by 20.2%. RG-BRN's 1-bit-body design leads an identically trained floating-point twin by 2.2 dB NMSE under a 60-degree inter-symbol phase offset. One weight set trained on Models A-F leads pooled-covariance LMMSE in power-averaged NMSE on each (1.3 dB overall). In register-transfer-level (RTL) simulation, the engine returns an isolated estimate in 7.09 microseconds and meets the receiver's readiness bound with an 8.59-microsecond margin. In a complete baseband-replay ZCU102 receiver, 7,680 read-back channel-memory words bit-match RTL simulation, the 1,600-packet PER lies inside software 95% intervals, and full-design programmable-logic power averages 2.67 W.
