---
title: "Designing Textual Interfaces To Enhance Llm Reasoning On Audio-Visual Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20085"
tags: ["提示优化", "音视频问答", "Qwen3-Omni"]
---

# Designing Textual Interfaces To Enhance Llm Reasoning On Audio-Visual Question Answering

研究文本接口设计对音视频问答提示优化的影响，比较直接推理、描述-推理与智能体三种架构，发现接口选择显著改变优化效果。

[阅读原文](https://arxiv.org/abs/2610.20085)

## 内容

arXiv:2610.20085v1 Announce Type: cross
Abstract: Automatic prompt optimization (APO) has shown strong effectiveness for text-based LLMs and LLM systems, but its application to audio-visual understanding systems requires suitable textual interfaces through which multimodal reasoning can be exposed to text-based optimizers. We investigate how the design of textual interfaces affects prompt optimization for multimodal reasoning, on the audio-visual question answering task. We compare three interface designs, including a direct inference system consisting of a single omni-modal large language model (OmniLLM), a captioner-reasoner system, and an agentic architecture in which a primary agent orchestrates subagent OmniLLMs. Experiments with Qwen3-Omni and Gemini show that direct prompt optimization provides model-dependent gains; the captioner-reasoner system and the agentic system expose more interpretable optimization interfaces but are harder to optimize, where error analysis of cases affected by optimization is conducted. Our study highlights textual interface design as an important factor in making prompt optimization effective for omni-modal reasoning systems. Our implementation details are specified in GitHub repo.
