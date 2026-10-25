---
title: "I built an experimental low bit LLM training method that matched FP32 perplexity at 53M parameters"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-10-26T02:30:42+08:00"
link: "https://discuss.huggingface.co/t/i-built-an-experimental-low-bit-llm-training-method-that-matched-fp32-perplexity-at-53m-parameters/191004"
tags: ["CECP", "低比特训练", "53M参数"]
---

# I built an experimental low bit LLM training method that matched FP32 perplexity at 53M parameters

开发者提出 CECP 低比特训练架构，53M 参数下验证困惑度 17.99，与 FP32 基线的 18.15 相当。

[阅读原文](https://discuss.huggingface.co/t/i-built-an-experimental-low-bit-llm-training-method-that-matched-fp32-perplexity-at-53m-parameters/191004)

## 内容

Hey everyone!

I’ve been working on an experimental LLM training architecture called **CECP (Co-Evolving Compositional Pre-Training)**, and I wanted to share some early results and get feedback from people working on quantization and model efficiency.

The idea came from a question I had a while ago:

**What if we trained language models to adapt to extreme compression during training, instead of training them normally and quantizing them afterward?**

That’s essentially what CECP explores.

The goal is to minimize the performance degradation associated with low-bit representations, potentially making larger models more accessible on consumer hardware.

### The results so far

I’ve been testing CECP against a conventional FP32 baseline using TinyStories.

My latest experiment used:

* Approximately 52.8M parameters
* 2,500 optimizer steps
* Three independent training seeds
* An NVIDIA Tesla T4
* Validation perplexity as the primary metric

**Results (lower is better):**

| Model | Mean Validation Perplexity |
| --- | --- |
| Dense FP32 | 18.146 ± 0.298 |
| CECP-256 | 17.986 ± 0.082 |

CECP achieved essentially the same validation perplexity as the full-precision baseline in this experiment.

It uses an aggressively compressed representation for its projection weights, with a nominal 1-bit-per-weight index payload plus additional supporting data.

One interesting observation is that CECP initially learns more slowly than dense FP32, but the validation curves converge as training progresses.

### The limitations

I want to be clear that these are still early results.

CECP currently requires more time to train than a conventional dense model, and these experiments are relatively small compared with modern LLM pretraining.

I also haven’t demonstrated that CECP outperforms established methods like BitNet, AQLM, or optimized low-bit quantization at larger scales.

The results suggest that the approach is worth investigating further, but they don’t establish general superiority.

### What’s next?

I’m planning to test larger models, evaluate actual exported model sizes, and compare against stronger low-bit baselines.

I’m also interested in whether compression-aware training becomes more effective as model size increases.

For now, I’ve published a research overview and benchmark screenshots on Hugging Face:

[huggingface.co](https://huggingface.co/Basique/CECP)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/d/9d501765925072207a220b70cfd70799526cea16_2_690x372.png)

### [Basique/CECP · Hugging Face](https://huggingface.co/Basique/CECP)

We’re on a journey to advance and democratize artificial intelligence through open source and open science.

The complete implementation is private while the architecture is still under development, but I’m sharing the preliminary results and general approach.

I’d genuinely appreciate feedback, particula

rly from anyone who’s worked with quantization-aware training, low-bit representations, or model-compression research.

**Does this look like a promising direction, and what would you consider the most important next benchmark?**

[![Screenshot 2026-10-24 201245](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/0/b073868b7be451ef9e39d4083d3a0eeebc41454e.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/0/b073868b7be451ef9e39d4083d3a0eeebc41454e.png "Screenshot 2026-10-24 201245")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-built-an-experimental-low-bit-llm-training-method-that-matched-fp32-perplexity-at-53m-parameters/191004)
