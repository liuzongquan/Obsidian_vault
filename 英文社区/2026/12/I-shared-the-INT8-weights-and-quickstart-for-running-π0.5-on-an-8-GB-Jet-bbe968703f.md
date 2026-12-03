---
title: "I shared the INT8 weights and quickstart for running π0.5 on an 8 GB Jetson"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-12-04T04:53:49+08:00"
link: "https://discuss.huggingface.co/t/i-shared-the-int8-weights-and-quickstart-for-running-0-5-on-an-8-gb-jetson/193084"
tags: ["π0.5", "INT8量化", "Jetson"]
---

# I shared the INT8 weights and quickstart for running π0.5 on an 8 GB Jetson

开发者开源π0.5的INT8权重与运行指南，在8GB Jetson上双摄测试占用约4.8GB内存，仿真任务成功率与BF16接近。

[阅读原文](https://discuss.huggingface.co/t/i-shared-the-int8-weights-and-quickstart-for-running-0-5-on-an-8-gb-jetson/193084)

## 内容

This was my first build after an accident. I wanted the next person to be able to start with something they could run, even if they were still figuring out what hardware to buy. I put the quantized weights and a notebook online alongside the Rust and CUDA runtime.

On the Jetson, the 3.3B π0.5 policy used 4,828 MiB of shared RAM in a standalone two-camera test. I also compared two configurations in a separate cloud simulation. Across 1,936 completed pairs, task success was 58.47% for five-step INT8 and 58.52% for ten-step BF16. Both the precision and the number of steps changed in that comparison.

If you try the notebook, I’d appreciate knowing where you got stuck or what you wanted to see before trying this on your own hardware.

[Technical writeup](https://aryanlikestocode.com/writings/anvil-1) · [Launch post on X](https://x.com/aryan559552/status/2128549832675496333)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-shared-the-int8-weights-and-quickstart-for-running-0-5-on-an-8-gb-jetson/193084)
