---
title: "What is Pathways? Single-controller training for large models"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/what-is-pathways-single-controller-training-for-large-models/"
tags: ["Pathways", "单控制器训练", "数据流图"]
---

# What is Pathways? Single-controller training for large models

Google介绍Pathways的单控制器训练机制，以全局数据流图与异步调度提升硬件利用率。

[阅读原文](https://developers.googleblog.com/what-is-pathways-single-controller-training-for-large-models/)

## 内容

Pathways is a single-controller distributed training system designed to coordinate large-scale model training across multiple accelerator groups by representing computations as a global dataflow graph. Unlike traditional SPMD models like DDP and FSDP that rely on synchronous collectives, Pathways uses asynchronous dispatch and a central scheduler to maximize hardware utilization and prevent deadlocks in complex workloads. By decoupling model definition from physical hardware via virtual devices, developers can efficiently scale complex training architectures and seamlessly handle dynamic workloads like reinforcement learning post-training.
