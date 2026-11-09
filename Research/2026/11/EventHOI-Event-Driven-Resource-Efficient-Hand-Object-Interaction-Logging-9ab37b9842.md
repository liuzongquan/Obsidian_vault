---
title: "EventHOI: Event-Driven Resource-Efficient Hand-Object Interaction Logging on Smartglasses"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09089"
tags: ["EventHOI", "事件相机", "智能眼镜"]
---

# EventHOI: Event-Driven Resource-Efficient Hand-Object Interaction Logging on Smartglasses

提出事件驱动的手物交互记录系统，后端功耗降5.8-10.4倍、上行带宽降2.9倍并适配BLE。

[阅读原文](https://arxiv.org/abs/2611.09089)

## 内容

arXiv:2611.09089v1 Announce Type: cross
Abstract: Hand-object interactions (HOIs) can be captured by smartglasses to learn how people manipulate objects in daily life. Automatic logging of these interactions from an egocentric perspective provides time-stamped evidence of daily actions for applications like memory assistance. However, continuous RGB capture and wireless transmission exceed the energy and bandwidth budgets of smartglasses. We present EventHOI, an event-driven sensing and compression system that couples selective RGB capture with HOI-aware encoding to enable egocentric logging over Bluetooth Low Energy (BLE) while preserving downstream HOI logging performance. Our key insight is to use low-power event sensing both to determine when RGB capture is needed and to identify where visual detail must be preserved. A lightweight IMU-based egomotion cancellation pipeline suppresses egomotion-induced events so that residual HOI motion can guide RGB triggering and spatial compression. We build a smartglasses prototype and conduct an end-to-end evaluation of EventHOI on a 50-hour egocentric benchmark with 97 subjects and a 20-hour real-world dataset we collect from 10 participants, together covering a broad range of daily-life scenarios and environments. Compared to RGB-only baselines, EventHOI reduces always-on backend power consumption by 5.8-10.4x and uplink bandwidth by 2.9x, with minimal HOI recognition accuracy loss. The resulting RGB uplink of less than 130 kbps fits within commodity BLE bandwidth budgets, making stable BLE video streaming feasible for egocentric HOI logging. Demo video and project website: https://eventhoi.github.io
