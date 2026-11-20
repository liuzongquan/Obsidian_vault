---
title: "Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch"
source: "Google Developers Blog"
category: "技术工程"
score: 78
published: ""
link: "https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/"
tags: ["On-Policy RL", "TPU", "JAX"]
---

# Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch

谷歌用JAX与Pallas在64块TPU v5p上消除训练-推理logprob漂移，实现稳定on-policy强化学习。

[阅读原文](https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/)

## 内容

How we eliminated floating-point train–inference logprob drift for on-policy LLM reinforcement learning across 64 Cloud TPU v5p chips using a generalizable four-part JAX and Pallas recipe in Tunix.
