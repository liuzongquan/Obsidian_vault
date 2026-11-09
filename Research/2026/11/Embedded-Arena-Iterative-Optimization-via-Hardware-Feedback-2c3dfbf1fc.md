---
title: "Embedded Arena: Iterative Optimization via Hardware Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16190"
tags: ["硬件在环", "MCU优化", "LLM智能体"]
---

# Embedded Arena: Iterative Optimization via Hardware Feedback

提出硬件在环LLM智能体优化框架，在真实MCU上迭代编译测量，实现250倍视觉模型压缩且精度损失低于3.3%。

[阅读原文](https://arxiv.org/abs/2606.16190)

## 内容

arXiv:2606.16190v2 Announce Type: replace-cross
Abstract: As AI moves into the physical world, from robots to environmental sensors to medical wearables, it increasingly relies on local inference to meet latency, communication, or privacy constraints. Optimizing models for heterogeneous edge hardware such as microcontrollers (MCUs) requires simultaneously satisfying hard physical constraints on memory, power, and temperature while preserving accuracy, a multidimensional optimization that is today performed manually by experts. We ask whether an LLM agent can autonomously navigate this complex, multi-turn pipeline guided by real hardware feedback, and introduce a hardware-in-the-loop agent arena in which the agent iteratively refines both model and firmware by compiling, flashing, and measuring on real hardware, enabling closed-loop optimization. Frontier models, including Claude Opus 4.7 and Gemini 3.1 Pro, fail entirely without hardware feedback (0% deployment success), whereas our hardware-in-the-loop formulation achieves the first successful deployment within three iterations and can surpass human expert results within seven. This agentic co-optimization achieves 250x compression for vision models with <3.3% accuracy loss and 400x for audio with <6% Feature Error Rate loss, enabling battery-free operation on a commercial MCU via solar harvesting. We demonstrate practical impact in two real-world systems: an elk-detection camera trap (96.7% accuracy) and a phonetic-transcription wearable (8.37% FER) for child development research.
