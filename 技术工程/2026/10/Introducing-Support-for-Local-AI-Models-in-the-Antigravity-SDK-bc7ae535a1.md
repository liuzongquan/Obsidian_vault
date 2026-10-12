---
title: "Introducing Support for Local AI Models in the Antigravity SDK"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/"
tags: ["Antigravity SDK", "Gemma 4", "本地模型"]
---

# Introducing Support for Local AI Models in the Antigravity SDK

Antigravity SDK新增本地模型支持，可通过LiteRT运行Gemma 4 26B并兼容Ollama、vLLM等推理服务。

[阅读原文](https://developers.googleblog.com/introducing-support-for-local-ai-models-in-the-antigravity-sdk/)

## 内容

The Google Antigravity SDK now empowers developers to execute offline, agentic workflows locally using models like Gemma 4 26B A4B via LiteRT. This update facilitates powerful hybrid orchestration architectures, allowing a cloud model to act as a lightweight planner while local models securely handle token-intensive tasks—like code auditing and patching—directly on-device. Furthermore, the SDK provides drop-in support for OpenAI-compatible inference servers like Ollama and vLLM, enabling the seamless creation of privacy-first, autonomous local utilities.
