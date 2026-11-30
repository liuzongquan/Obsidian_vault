---
title: "Error-Characteristic Analysis and Context-Aware Demodulation for Event-Camera-Based VLC"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37350"
tags: ["事件相机VLC", "上下文解调", "ET-CNN"]
---

# Error-Characteristic Analysis and Context-Aware Demodulation for Event-Camera-Based VLC

分析事件相机可见光通信的误码特征，提出上下文感知解调与事件时序CNN解调器。

[阅读原文](https://arxiv.org/abs/2611.37350)

## 内容

arXiv:2611.37350v1 Announce Type: new
Abstract: Event-camera-based visible light communication (VLC) is promising for communicating high-bandwidth data, since event cameras offer high temporal resolution with low data redundancy, which is suitable for high-speed LED modulation. However, fixed-bit-bin demodulation based on event counts ignores temporal event spread across bit boundaries. Consequently, bit errors are affected by neighboring bit patterns. In this work, we analyze the error characteristics of a single-transmitter event-camera VLC setup by focusing on a target bit and its neighboring bits. The results show that errors are concentrated in specific local polarity patterns, e.g., 0101 and 0100. Based on this observation, we propose context-aware demodulation (CAD), which adjusts event weights and decision intervals based on the neighboring-bit context. We also propose an event-temporal convolutional neural network (ET-CNN) demodulator that learns the temporal distribution of events around each target bit. Indoor static and moving-transmitter experiments show that both methods improve demodulation performance. ET-CNN achieves a bit error rate (BER) below 0.0001 at a data rate of 192 kbit/s and a communication distance of 3 m.
