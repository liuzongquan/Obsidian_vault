---
title: "DVD: Dynamic Vector Decoding for Efficient MLLM-based Perception"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12266"
tags: ["DVD", "MLLM感知", "向量解码"]
---

# DVD: Dynamic Vector Decoding for Efficient MLLM-based Perception

提出DVD动态向量解码，将2D/3D感知表示为紧凑离散token，降低MLLM token开销与延迟。

[阅读原文](https://arxiv.org/abs/2610.12266)

## 内容

arXiv:2610.12266v1 Announce Type: cross
Abstract: Multimodal large language models have made remarkable progress in bridging vision and language, facilitating various perception tasks essential for human-machine interaction, robotics, and autonomous driving. However, existing MLLM-based perception methods predominantly rely on text-based coordinate representation, which suffers from excessive token overhead, or fixed-range quantization, which suffers from range and precision constraints, especially for 3D domains with unbounded spatial range and high localization accuracy requirements. To address these challenges, we propose a dynamic vector decoding method named DVD, which unifies the representation of 2D and 3D perception tasks. Specifically, we first transform diverse perceptual representation (i.e., 2D bounding boxes, 2D masks, and 3D bounding boxes) into 1D vector sequences, which are then mapped to compact discrete tokens in the high-dimensional space. Then, a lightweight de-tokenizer enables seamless integration with MLLMs by decoding output tokens back to original 2D and 3D perceptual representations. Extensive experiments on 2D and 3D perception benchmarks including RefCOCO series, SUN-RGBD, KITTI, Hypersim, nuScenes demonstrate that DVD achieves superior performance in 2D and 3D tasks and reduces significantly the token overhead and inference latency. DVD provides an efficient and general framework for integrating perception capabilities into MLLMs, overcoming the inherent limitations of existing methods.
