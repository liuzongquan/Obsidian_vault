---
title: "AgentTrace: Execution-Level Fingerprinting of Black-Box LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32092"
tags: ["AgentTrace", "指纹识别", "马尔可夫链"]
---

# AgentTrace: Execution-Level Fingerprinting of Black-Box LLM Agents

通过结构化歧义探针触发序列化失败并建模修复轨迹，黑盒LLM代理归属准确率达96.0%。

[阅读原文](https://arxiv.org/abs/2610.32092)

## 内容

arXiv:2610.32092v1 Announce Type: cross
Abstract: Verifying the provenance of autonomous LLM agents is a critical security challenge. Existing semantic attribution is easily obfuscated by system prompts, while active watermarking conflicts with schema-constrained tool generation. We propose AgentTrace, an active framework that identifies the foundation model behind a black-box agent via observable execution traces. AgentTrace injects structurally ambiguous probes to trigger tokenization-sensitive serialization failures at rigid tool interfaces. While these initial failures provide coarse-grained separation across model families, the temporal sequence of subsequent repair operations reveals fine-grained, model-specific recovery behaviors. By modeling these multi-step trajectories with lightweight Markov chains, AgentTrace achieves 96.0% attribution accuracy under adversarial identity spoofing. Crucially, sequential repair modeling successfully distinguishes the evaluated intra-family variants sharing identical tokenizers (e.g., Llama-3 8B/70B), substantially outperforming unordered behavioral statistics while remaining robust against prompt obfuscation and temperature scaling.
