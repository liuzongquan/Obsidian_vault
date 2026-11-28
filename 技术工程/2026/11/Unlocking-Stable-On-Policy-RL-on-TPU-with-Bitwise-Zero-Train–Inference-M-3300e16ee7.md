---
title: "Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch"
source: "Google Developers Blog"
category: "技术工程"
score: 79
published: ""
link: "https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/"
tags: ["On-Policy RL", "TPU v5p", "Tunix"]
---

# Unlocking Stable On-Policy RL on TPU with Bitwise-Zero Train–Inference Mismatch

谷歌用 JAX 与 Pallas 方案在 64 颗 TPU v5p 上消除训练与推理的 logprob 漂移，实现逐位零不一致的在线策略强化学习。

[阅读原文](https://developers.googleblog.com/unlocking-stable-on-policy-rl-on-tpu-with-bitwise-zero-traininference-mismatch/)

## 内容

How we eliminated floating-point train–inference logprob drift for on-policy LLM reinforcement learning across 64 Cloud TPU v5p chips using a generalizable four-part JAX and Pallas recipe in Tunix.
