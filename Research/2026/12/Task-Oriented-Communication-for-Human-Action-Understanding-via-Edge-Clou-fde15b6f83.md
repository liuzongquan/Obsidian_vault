---
title: "Task-Oriented Communication for Human Action Understanding via Edge-Cloud Co-Inference"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07354"
tags: ["TOAU", "任务导向通信", "边云协同"]
---

# Task-Oriented Communication for Human Action Understanding via Edge-Cloud Co-Inference

传输离散动作token实现边云协同动作理解，传输量降至约1%。

[阅读原文](https://arxiv.org/abs/2605.07354)

## 内容

arXiv:2605.07354v2 Announce Type: replace-cross
Abstract: The expanding application of smart sensing has created a growing demand for the accurate understanding of human action at the network edge. Traditional approaches require massive video data to be transmitted from resource-constrained edge devices to powerful cloud servers, incurring prohibitive uplink bandwidth consumption and unacceptable latency while raising privacy concerns. To overcome these bottlenecks, we propose a task-oriented communication framework for human action understanding (TOAU) through edge-cloud collaboration. Our framework utilizes a monocular pose estimator to extract continuous joint coordinates from raw videos, followed by a vector quantized variational autoencoder (VQ-VAE) to convert these coordinates into discrete motion tokens. Consequently, only a compact sequence of codebook indices is transmitted over the network, consuming as few as 9 bits per frame and avoiding privacy leakages. At the cloud server, a lightweight projector aligns these motion tokens with the embedding space of a large vision-language model (VLM) to facilitate complex action understanding, which is trained with an efficient instruction tuning paradigm. Comprehensive evaluations on three benchmarks demonstrate that our TOAU system reduces the transmission payload to approximately 1% and the system latency to around 20% compared to video codec-based solutions, while delivering comparable action understanding accuracy.
