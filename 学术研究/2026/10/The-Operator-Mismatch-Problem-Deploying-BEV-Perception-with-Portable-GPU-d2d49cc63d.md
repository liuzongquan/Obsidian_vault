---
title: "The Operator Mismatch Problem: Deploying BEV Perception with Portable GPU Compute"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11504"
tags: ["BEVPIPE", "BEV感知", "算子不匹配"]
---

# The Operator Mismatch Problem: Deploying BEV Perception with Portable GPU Compute

指出BEV感知部署的算子不匹配问题，提出BEVPIPE实现19.5倍端到端加速并保持98.5% mAP。

[阅读原文](https://arxiv.org/abs/2610.11504)

## 内容

arXiv:2610.11504v1 Announce Type: new
Abstract: Modern autonomous driving systems rely on bird's-eye-view (BEV) perception models that fuse camera and LiDAR inputs to detect objects in 3D space. These models are accurate, but they cannot be deployed through standard inference runtimes. The reason is an operator mismatch between dense convolutions (which runtimes handle well), sparse 3D convolutions (which runtimes cannot represent), and geometric scatter operations (which runtimes have no vocabulary for). Today, every sparse convolution library is CUDA-only and PyTorch-coupled, locking BEV deployment to a single vendor's hardware and a single execution framework.
We present BEVPIPE, a framework for deploying multimodal BEV perception pipelines using portable GPU compute APIs and integrating them with production inference runtimes. BEVPIPE partitions the model into runtime-managed dense subgraphs and three external operator extensions (voxelizer, sparse encoder, BEV projector), connected through a shared GPU memory space. BEVPIPE achieves a 19.5x end-to-end speedup over conventional deployments while retaining 98.5% of reference mAP. We also showcase that BEVPIPE is portable across different GPU backends.
