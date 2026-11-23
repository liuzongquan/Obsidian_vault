---
title: "Hkimi: Running Kimi K3.1 Pro (2.8T) on a single consumer GPU without quantization"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-23T20:29:32+08:00"
link: "https://discuss.huggingface.co/t/hkimi-running-kimi-k3-1-pro-2-8t-on-a-single-consumer-gpu-without-quantization/192401"
tags: ["hkimi", "Kimi K3.1 Pro", "SSD流式加载"]
---

# Hkimi: Running Kimi K3.1 Pro (2.8T) on a single consumer GPU without quantization

开发者开源推理引擎hkimi，借助SSD流式加载与MoE卸载，在单张RTX 4090上无量化运行2.8T参数Kimi K3.1 Pro，速度约0.17 token/s。

[阅读原文](https://discuss.huggingface.co/t/hkimi-running-kimi-k3-1-pro-2-8t-on-a-single-consumer-gpu-without-quantization/192401)

## 内容

Hey everyone,

I’m an AI engineer student and I’ve been experimenting with local AI models for a while now.

One thing that’s always bothered me is that some of the most powerful open weight models are available to everyone, but actually running them yourself requires a ridiculous amount of hardware.

I wanted to see if I could make that a bit more accessible, so I started working on a project called **Hybrid Kimi (hkimi)**.

I took inspiration from existing research on SSD streaming and MoE offloading, and built my own inference engine for Kimi K3.1 Pro (2.8T parameters).

I tested it on a rented RTX 4090 machine with a 64GB RAM budget and a 2TB NVMe SSD, mainly because I didn’t want to clear all that space on my own PC.

It actually worked without quantization or pruning, although it’s pretty slow at around 0.17 tokens/sec.

I’m still working on improving it, especially the inference speed, and I’d love to hear what others think. If anyone has suggestions or experience with similar approaches, I’d really appreciate the advice.

Here’s the project with the source code and benchmarks:

[huggingface.co](https://huggingface.co/Ozomozyan/hkimi)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/a/9/a9c383227c6a11881377f0a4c486091ff800c7b2_2_690x372.png)

### [Ozomozyan/hkimi · Hugging Face](https://huggingface.co/Ozomozyan/hkimi)

Text Generation model. Download, explore files and run it on Hugging Face.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/hkimi-running-kimi-k3-1-pro-2-8t-on-a-single-consumer-gpu-without-quantization/192401)
