---
title: "Enabling AWS Cloud FPGA Development Using High-Level Vitis HLS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06829"
tags: ["Vitis HLS", "AWS F2", "FPGA"]
---

# Enabling AWS Cloud FPGA Development Using High-Level Vitis HLS

给出AWS F2 FPGA上从Vitis HLS到AFI的完整工具链与四级验证方法，实测性能弱于CPU/GPU。

[阅读原文](https://arxiv.org/abs/2611.06829)

## 内容

arXiv:2611.06829v1 Announce Type: cross
Abstract: We present a toolchain for development of ML models on AWS EC2 F2 cloud FPGA infrastructure from high-level language, implementing a complete Vitis HLS to HDK bridge to AFI workflow that has been absent from the academic literature despite eight years of AWS FPGA availability. We introduce a four-level methodology (FP32 PyTorch, bit-accurate quantized Python, HLS C-simulation, physical FPGA) to aid in localizing errors, including FPGA-specific circuit errors. Together these tools allow coding agents to effectively implement FPGA designs from user directions, testing and debugging as needed. We document the deployment workflow, timing closure strategies, and practical HLS engineering decisions that proved crucial. We validate using TinyBERT fine-tuned for address Named Entity Recognition, implementing the embedding layer and the first of four encoder layers on the FPGA hardware. Our implementation streams weights from host DRAM, yielding poor performance compared to CPU/GPU implementations; we discuss forward paths.
