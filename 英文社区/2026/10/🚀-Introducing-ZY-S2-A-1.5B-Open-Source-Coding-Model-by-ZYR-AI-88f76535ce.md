---
title: "🚀 Introducing ZY-S2: A 1.5B Open-Source Coding Model by ZYR AI"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-10-31T17:21:45+08:00"
link: "https://discuss.huggingface.co/t/introducing-zy-s2-a-1-5b-open-source-coding-model-by-zyr-ai/191260"
tags: ["ZY-S2", "1.5B参数", "代码模型"]
---

# 🚀 Introducing ZY-S2: A 1.5B Open-Source Coding Model by ZYR AI

ZYR AI发布1.5B开源代码模型ZY-S2，基于Qwen2.5-Coder微调，HumanEval+达74.2%。

[阅读原文](https://discuss.huggingface.co/t/introducing-zy-s2-a-1-5b-open-source-coding-model-by-zyr-ai/191260)

## 内容

# :rocket: Introducing ZY-S2: A 1.5B Open-Source Coding Model by ZYR AI

Hey Hugging Face community! ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=16 ":waving_hand:")

We’re excited to officially introduce **ZY-S2**, a lightweight, open-source AI model developed by **ZYR AI**, focused on coding performance, efficiency, and accessibility.

Our goal is simple: **Small models deserve big capabilities.**

![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") **Model:** [zyr-AGENT/ZY-S2 · Hugging Face](https://huggingface.co/zyr-AGENT/ZY-S2)

## :brain: What is ZY-S2?

ZY-S2 is a 1.5-billion-parameter coding model built through fine-tuning Qwen2.5-Coder-1.5B.

Rather than focusing on increasing parameter counts, we explored how far targeted post-training could push a compact model.

**Key highlights:**

* ![:high_voltage:](https://emoji.discourse-cdn.com/apple/high_voltage.png?v=16 ":high_voltage:") 1.5B parameters
* ![:laptop:](https://emoji.discourse-cdn.com/apple/laptop.png?v=16 ":laptop:") Optimized primarily for Python coding
* ![:brain:](https://emoji.discourse-cdn.com/apple/brain.png?v=16 ":brain:") Trained with a focus on code generation and problem-solving
* ![:desktop_computer:](https://emoji.discourse-cdn.com/apple/desktop_computer.png?v=16 ":desktop_computer:") Supports local CPU inference
* ![:package:](https://emoji.discourse-cdn.com/apple/package.png?v=16 ":package:") Available in GGUF and Safetensors formats
* ![:unlocked:](https://emoji.discourse-cdn.com/apple/unlocked.png?v=16 ":unlocked:") Open-source under Apache 2.0

## :bar_chart: Benchmark Results

We evaluated ZY-S2 against established small language models using our SLMFrontier coding benchmark.

| Model | Coding Score | HumanEval+ | MBPP+ |
| --- | --- | --- | --- |
| **ZY-S2 (1.5B)** | **68.0%** | **74.2%** | 63.7% |
| Qwen2.5-Coder-1.5B | 63.5% | 63.2% | 63.7% |
| Qwen2.5-Coder-0.5B | 47.0% | 52.1% | 43.5% |
| Llama-3.2-1B | 38.0% | 27.0% | 45.6% |

All models in this coding comparison were evaluated using the same CPU llama.cpp harness and Q5\_K\_M quantization.

ZY-S2 achieved a **68.0% coding score**, compared with **63.5% for its 1.5B Qwen baseline**.

These are promising results for a compact model, although confidence intervals overlap and performance on other tasks varies.

## :desktop_computer: Run ZY-S2 Locally

You can run the quantized model using Ollama:

```
ollama run hf.co/zyr-AGENT/ZY-S2:Q5_K_M
```

The Q5\_K\_M GGUF is approximately 1.1 GB, making local experimentation possible without expensive GPU hardware.

## :microscope: What We’re Still Improving

ZY-S2 is not a general-purpose frontier model. Its main strength is Python coding, while mathematical reasoning, tool use, agentic tasks, and safety remain areas for improvement.

We believe transparent evaluations, including limitations, are essential to meaningful open-source AI development.

## :globe_showing_europe_africa: Join the Discussion

We’re sharing ZY-S2 with the community to encourage independent testing, feedback, and collaboration.

We’d love to hear:

* How does ZY-S2 perform on your coding tasks?
* What should we prioritize in future releases?
* Which benchmarks would you like to see next?
* What would make compact coding models more useful for real-world developers?

![:star:](https://emoji.discourse-cdn.com/apple/star.png?v=16 ":star:") If you find our work interesting, consider supporting the project by liking the model repository or following **ZYR AI** on Hugging Face. Your feedback and support mean a lot!

**![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") Try ZY-S2:** [zyr-AGENT/ZY-S2 · Hugging Face](https://huggingface.co/zyr-AGENT/ZY-S2)

*Built by ZYR AI — Pushing the boundaries of small language models.*

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/introducing-zy-s2-a-1-5b-open-source-coding-model-by-zyr-ai/191260)
