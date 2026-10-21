---
title: "Integrating TorchTPU into TorchTitan and Optimizing Models for TPU"
source: "Google Developers Blog"
category: "技术工程"
score: 75
published: ""
link: "https://developers.googleblog.com/integrating-torchtpu-into-torchtitan-and-optimizing-models-for-tpu/"
tags: ["TorchTPU", "TorchTitan", "Pallas内核"]
---

# Integrating TorchTPU into TorchTitan and Optimizing Models for TPU

Google 将 TorchTPU 接入 TorchTitan，提供 SimpleFSDP、Graph Trainer 与 Pallas 自定义内核以提升 TPU 上的 MFU。

[阅读原文](https://developers.googleblog.com/integrating-torchtpu-into-torchtitan-and-optimizing-models-for-tpu/)

## 内容

TorchTPU integrates a native torch.device("tpu") backend directly into PyTorch, allowing developers to train large-scale models on Google Cloud TPUs without rewriting code in JAX. The TorchTitan TPU fork enhances this with production-grade scaling primitives like SimpleFSDP, Graph Trainer, and custom Pallas kernels that achieve high Model Flops Utilization (MFU) across dense and MoE architectures. Developers can leverage these battle-tested optimization playbooks, recipes, and the Hugging Face modeling backend to efficiently scale their own workloads on TPU infrastructure.
