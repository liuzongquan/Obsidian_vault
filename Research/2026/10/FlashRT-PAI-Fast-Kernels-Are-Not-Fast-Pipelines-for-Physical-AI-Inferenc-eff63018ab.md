---
title: "FlashRT-PAI: Fast Kernels Are Not Fast Pipelines for Physical AI Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24349"
tags: ["FlashRT-PAI", "VLA推理", "低延迟"]
---

# FlashRT-PAI: Fast Kernels Are Not Fast Pipelines for Physical AI Inference

提出FlashRT-PAI低延迟推理引擎，通过内核融合与流水线协同实现1.3-12.66倍加速。

[阅读原文](https://arxiv.org/abs/2610.24349)

## 内容

arXiv:2610.24349v1 Announce Type: new
Abstract: Vision-language-action (VLA), video-action (VA), and world action models (WAMs) form the backbone of modern physical AI systems, yet their real-time single-batch inference remains a defining bottleneck. Latency is dominated not by individual kernel computation, but by system-level overhead: thousands of short kernel launches, intermediate data movement across operator boundaries, and redundant recomputation across consecutive decisions. General-purpose graph compilers cannot address these costs, as they optimize individual calls in isolation and lack visibility into cross-call state semantics and global pipeline structure. We present FLASHRT-PAI, a low-latency inference engine built around model-hardware pipeline co-design rather than isolated kernel optimization. FLASHRT-PAI combines three core mechanisms: deep kernel fusion with launch overlap eliminates inter-operator boundaries and launch gaps; an execution contract formalizes the pipeline's stage DAG, update rates, and named buffers to enable cross-decision state reuse and selective refresh; and execution-state capsules enable fast snapshot, restore, and fork of persistent pipeline state. The system also supports drop-in acceleration of unmodified PyTorch models via parity- and latency-gated kernel replacement. Evaluation covers six policies on RTX 5090 and four on Jetson AGX Thor. At matched 16-bit precision, FLASHRT-PAI is 1.3-3.7x faster than official compiled paths. Combining pipeline co-design with reduced precision delivers 3.38-12.66x speedup over official eager implementations. In LIBERO-10, four-bit pi0.5 achieves 94.04% success on Thor and 93.32% on RTX 5090, compared with 92.4% for the measured official FP16 reference. FLASHRT-PAI is open source, distributed via Hugging Face Kernel Hub, and its opt-in pi0.5 kernels have been adopted into the LeRobot framework.
