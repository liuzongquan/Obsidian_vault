---
title: "Onnx2TEE: Automated Graph-Aware Model Partitioning for TEE-based Edge AI Protection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33262"
tags: ["Onnx2TEE", "TEE", "边缘AI"]
---

# Onnx2TEE: Automated Graph-Aware Model Partitioning for TEE-based Edge AI Protection

提出Onnx2TEE自动图感知划分ONNX模型到TEE，在Jetson与Arm TrustZone上保护参数密集层并降低推理延迟。

[阅读原文](https://arxiv.org/abs/2611.33262)

## 内容

arXiv:2611.33262v1 Announce Type: cross
Abstract: AI models are increasingly being deployed at the edge. Since these models often require significant research and development to produce, are often deployed in potentially hostile environments, and downstream systems often rely on accurate data; protecting them from theft or manipulation is worthy of serious consideration. Trusted Execution Environments (TEEs), which provide hardware-enforced separation of software execution, can protect model weights but impose strict resource constraints, making full-model execution impractical for large neural networks. We present Onnx2TEE, an automated, model-independent pipeline that partitions ONNX models across rich, trusted execution environments for non-sequential feed-forward networks using graph-aware segmentation to preserve computational dependencies while minimizing boundary communication and reducing TEE-induced inference latency. Evaluation on an NVIDIA Jetson AGX Orin using an Arm TrustZone TEE demonstrates that model parameters can be highly concentrated in individual segments, supporting selective protection of parameter-dense model components. The evaluation further shows that the generated trusted app's memory requirements depend on both computation and intermediate tensor sizes.
