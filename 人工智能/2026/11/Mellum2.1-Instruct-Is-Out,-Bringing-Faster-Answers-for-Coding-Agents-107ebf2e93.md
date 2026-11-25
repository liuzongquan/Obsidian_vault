---
title: "Mellum2.1 Instruct Is Out, Bringing Faster Answers for Coding Agents"
source: "The JetBrains Blog"
category: "人工智能"
score: 85
published: "2026-11-25T19:00:00+08:00"
link: "https://blog.jetbrains.com/ai/2026/11/mellum2-1-instruct-is-out-bringing-faster-answers-for-coding-agents/"
tags: ["Mellum2.1 Instruct", "12B MoE", "编码Agent"]
---

# Mellum2.1 Instruct Is Out, Bringing Faster Answers for Coding Agents

JetBrains开源Mellum2.1 Instruct，基于12B MoE架构（2.5B激活参数），并配MTP头以提速1.8倍，面向子代理与工具调用。

[阅读原文](https://blog.jetbrains.com/ai/2026/11/mellum2-1-instruct-is-out-bringing-faster-answers-for-coding-agents/)

## 内容

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/5-closing-banner-hugging-face.png)

**The faster sibling of Mellum2.1 Thinking, built for sub-agents, tool loops, and chat.**

In October, we [released](https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/) Mellum2.1 Thinking, an open 12B mixture-of-experts model with 2.5B active parameters, trained to work as a coding agent. Today, we are releasing its sibling, Mellum2.1 Instruct. It is built on the same architecture and trained identically, but it gives straight answers without including its chain of thought.

What sets Mellum2.1 apart from [Mellum2](https://blog.jetbrains.com/ai/2026/06/mellum2-goes-open-source-a-fast-model-for-ai-workflows/) is its post-training phase: large-scale reinforcement learning on repository-level tasks in real environments, built on NVIDIA NeMo open-source training libraries – [NeMo RL](https://github.com/NVIDIA-NeMo/RL) and [NeMo Megatron-Bridge](https://github.com/NVIDIA-NeMo/Megatron-Bridge) for efficient large-scale distributed training.

As promised, [this October](https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/) we released the multi-token prediction (MTP) head for Mellum2.1 Thinking, making token generation up to 1.8x faster. Mellum2.1 Instruct is released together with its MTP head.

[Try Mellum](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct)

## Why an Instruct model, and when to use it

Reasoning models, such as Mellum2.1 Thinking, are a good fit for tasks that require a step-by-step approach, like finding the root cause of a failing test. But much of a coding agent’s work is simpler, like a small fix, a command to run, or a question about the code. In these cases, reasoning adds time and computing resources without adding quality.

This is especially true when the model runs locally – every extra thinking token adds to the time you’re waiting. After the Thinking release, we received many requests from the local-inference community for a more concise model for moderately hard tasks.

That is where Mellum2.1 Instruct fits in – either on its own or as the fast worker next to a stronger model. On agentic coding tasks, it generates about half as many tokens as the Thinking variant and performs almost as well on SWE-bench Verified. On hard algorithmic and math problems, such as those in LiveCodeBench and AIME, thinking is crucial, and so Mellum2.1 Thinking remains the better choice.

[![Bar chart of tokens generated per task by Mellum2.1 Instruct and Mellum2.1 Thinking. Total, including reasoning, text and tool calls: 5.6k vs 10.1k, 45% fewer for Instruct. Without tool calls: 2.4k vs 8.8k, 73% fewer.](https://blog.jetbrains.com/wp-content/uploads/2026/11/mellum2.1-instruct-tokens-1.png)](https://blog.jetbrains.com/wp-content/uploads/2026/11/mellum2.1-instruct-tokens-1.png)

[![Bar chart of benchmark scores for Mellum2.1 Instruct and Mellum2.1 Thinking. SWE-bench Verified: 40.4 vs 47.0. LiveCodeBench v6: 53.7 vs 82.0. BFCL v4: 46.5 vs 62.3. AIME 25/26: 61.1 vs 83.3.](https://blog.jetbrains.com/wp-content/uploads/2026/11/mellum2.1-instruct-vs-thinking-scores-1.png)](https://blog.jetbrains.com/wp-content/uploads/2026/11/mellum2.1-instruct-vs-thinking-scores-1.png)

## Performance on benchmarks

We compared Mellum2.1 Instruct with its predecessor, Mellum2 Instruct, and two open models in the same class, Qwen3.5 9B and Gemma 4 E4B, both with thinking turned off.

The biggest gain is on the agentic benchmark SWE-bench Verified, where the score doubled compared with the previous Instruct release. The new training also improved code generation, where Mellum2.1 Instruct now leads the group, and multi-step tool use, where it is level with Qwen3.5 9B.

Qwen3.5 9B scores higher on SWE-bench Verified, but Mellum2.1 activates only 2.5B parameters per token. As a result, it generates tokens about 1.4x faster than Qwen3.5 9B for a single request and about 1.8x faster under load, as shown in our October [post](https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/).

![Bar charts of six benchmarks (SWE-bench Verified, MultiPL-E, ToolHop, WorkBench, IFEval, AIME 25/26) comparing Mellum2.1 Instruct with Mellum2 Instruct, Gemma 4 E4B and Qwen3.5-9B. Mellum2.1 Instruct scores higher than Mellum2 Instruct on all six, by 4.2 to 28.8 points.](https://blog.jetbrains.com/wp-content/uploads/2026/11/mellum2.1-instruct-benchmarks-2.png)

## How we trained it

Mellum2.1 Instruct went through the same two reinforcement learning stages as Thinking. First, it learned to solve standalone tasks in code, math, tool use, and instruction following. Then it learned to work as an agent in real repositories, using shell and file tools inside a sandbox and being rewarded only when the hidden tests passed.

We made two adjustments for Instruct. We tuned the length penalty for a model that answers without thinking, which keeps its answers concise and reduces the number of tokens without sacrificing quality. We also brought generation and training into closer agreement, which makes training more stable.

Both stages are built on NVIDIA NeMo open-source training libraries. NeMo RL, a post-training library, runs generation and training asynchronously, and NeMo Megatron-Bridge handles the weight updates across the large-scale distributed clusters of NVIDIA H200 and B300 GPUs. Together they let a single run collect about half a million agent trajectories from 10,000 concurrent sandboxes.

This release builds on open research, frameworks, and datasets. That is why Mellum2.1 is also open for others to build on.

## **Get started with Mellum2.1**

Both variants of Mellum2.1 are available on Hugging Face under Apache 2.0. Each one also comes in two additional versions:

* GGUF files for running the model on your own machine ([Instruct](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct-GGUF), [Thinking](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF)).
* A multi-token prediction (MTP) head that makes generation up to 1.8x faster ([Instruct](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct-MTP), [Thinking](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-MTP)).

If you’re building coding agents, sub-agents, or AI tools that run on your own infrastructure, we’d love for you to try Mellum2.1. Tell us what works and what doesn’t in the comments below or in discussions on [Hugging Face](https://huggingface.co/JetBrains). Your feedback will shape the next version.

[Try Mellum](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct)
