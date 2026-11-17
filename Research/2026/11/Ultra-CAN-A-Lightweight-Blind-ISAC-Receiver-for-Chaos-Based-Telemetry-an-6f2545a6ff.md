---
title: "Ultra-CAN: A Lightweight Blind ISAC Receiver for Chaos-Based Telemetry and Local-Seed Ranging in the Internet of Drones"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19529"
tags: ["Ultra-CAN", "无人机", "神经接收器"]
---

# Ultra-CAN: A Lightweight Blind ISAC Receiver for Chaos-Based Telemetry and Local-Seed Ranging in the Internet of Drones

提出轻量盲ISAC神经接收器Ultra-CAN，用单一混沌波形同时完成无人机遥测解码与测距。

[阅读原文](https://arxiv.org/abs/2611.19529)

## 内容

arXiv:2611.19529v1 Announce Type: new
Abstract: The Internet of Drones (IoD) needs secure telemetry and proximity sensing within the SWaP-C constraints. We show that a single blind neural receiver driven by one chaos-based waveform performs both functions without a separate radar transceiver. In telemetry mode it decodes a peer's burst blindly; in radar mode it regenerates the per-burst chaotic reference locally and ranges the echoes of its own transmission. Ultra-CAN pairs a shared $64$-dimensional representation with two ultra-light backbones, an attention-pooled Conv1D network and a multi-head QKV network ($27.6$k--$44.2$k parameters), feeding communication and sensing heads. Both ship as int8 TensorFlow Lite Micro firmware; the Conv1D receiver decides a burst in $16.9$ ms on a $240$ MHz microcontroller with $24.2$ KiB of activations, a measured energy of $2.2$-$3.4$ mJ per burst, and float-equivalent decisions, sustaining up to $59$ bit/s of telemetry or a $7.4$ Hz range track. The two variants rank first and second among learned demodulators in four aerial swarm scenarios, with a pooled BER down to $4.6 \times 10^{-4}$ on the single-echo link ($2.4 \times 10^{-3}$ with three echoes). Its sensing head identifies true obstacles in $66.8\%$ of peer-laden bursts (vs $42\%$ matched filtering, $44\%$ OFDM-ISAC, $48\%$ peak-picker ceiling). A peer-exclusion gate cuts peer reports from $4.4\%$ to $0.02\%$ of answered bursts, answering $23.5\%$ of total bursts ($75\%$ on the exact tap) with $0.70$ m/s velocity tracking. In-domain refitting recovers telemetry BER by up to three orders of magnitude under 3GPP channels, jamming-aware training restores the link, and frequency agility adds a $6$--$9$ dB margin against partial-band jamming.
