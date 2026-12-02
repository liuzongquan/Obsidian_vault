---
title: "Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/"
tags: ["On-Policy RL", "TPU v5p", "JAX"]
---

# Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch

介绍在64颗TPU v5p上用JAX与Pallas消除训练推理logprob漂移，实现稳定的on-policy强化学习。

[阅读原文](https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/)

## 内容

How we eliminated floating-point train–inference logprob drift for on-policy LLM reinforcement learning across 64 Cloud TPU v5p chips using a generalizable four-part JAX and Pallas recipe in Tunix.
