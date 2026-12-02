---
title: "Talk to look: Modulating spiking-based visual attention through keyword spotting on FPGA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02074"
tags: ["脉冲神经网络", "FPGA", "视觉注意力"]
---

# Talk to look: Modulating spiking-based visual attention through keyword spotting on FPGA

实现语音关键词驱动的脉冲视觉注意力系统，FPGA上端到端延迟62微秒、功耗低于0.5W。

[阅读原文](https://arxiv.org/abs/2612.02074)

## 内容

arXiv:2612.02074v1 Announce Type: new
Abstract: Selective visual attention allows biological systems to process only behaviorally relevant regions of a scene, combining stimulus-driven saliency with goal-directed control. Spiking models of visual attention based on perceptual grouping compute stimulus-driven saliency efficiently from event-based data, but have so far remained purely bottom-up. We present a bio-inspired system in which spoken directional keywords steer spiking-based visual attention. Keywords are recognized from the events of a neuromorphic auditory sensor by a graph neural network on an FPGA, with an end-to-end latency of 62 {\mu}s and an estimated power consumption below 0.5 W. The network is trained on SpeechEnergy, our voice-range spiking version of the Google Speech Commands dataset, which reduces the event rate by 77%. Following principles of human attention, each direction word shifts attention towards the indicated side until it lands on an object, without prior knowledge of its location, and the object is then maintained by a multiplicative attention field. The system was evaluated on simulated, monitor-recorded and real-world event data, with written, recorded and live spoken commands. With written commands and without clutter, attention reached the nearest object in the commanded direction in 98.4-100% of steps (90.7% in cluttered real scenes). With keywords recognized by the FPGA, it reached the instructed object in 74.7-83.6% of steps without clutter, and still settled on an object in nearly every step. These results demonstrate a compact, efficient bio-inspired system that brings top-down, language-driven guidance to visual attention for robotic systems.
