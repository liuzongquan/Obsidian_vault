---
title: "Brebus: the models of this hub on your own computer, in an app written in C"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-16T19:44:27+08:00"
link: "https://discuss.huggingface.co/t/brebus-the-models-of-this-hub-on-your-own-computer-in-an-app-written-in-c/191939"
tags: ["Brebus", "本地推理", "Janas-LLM"]
---

# Brebus: the models of this hub on your own computer, in an app written in C

Janas发布用C写的开源应用Brebus，本地运行HF模型，宣称80B MoE达26.4 tok/s。

[阅读原文](https://discuss.huggingface.co/t/brebus-the-models-of-this-hub-on-your-own-computer-in-an-app-written-in-c/191939)

## 内容

Today’s release of Janas brings **Brebus**, its app (Linux for now, Windows next): the models of this machine, a chat with them and a server for other programs, in a window of its own. No cloud, no account, open source (GPL-3.0).

**Models from Hugging Face, two ways.** The 18 JNS models of this organization - Qwen3, Qwen3.5, Qwen3.6, Qwen3.8, Qwen3-Coder, Gemma 4, Nemotron 3.5 Bolt - download from Brebus’s catalog, each checked against its SHA-256, with what it asks of your memory shown first. Any other model is searched on the Hub by name: Brebus lists the repositories with GGUF files, each file with its size, and converts the one you pick on your machine.

**An engine that adapts to the machine.** Janas-LLM measures the memory, the CPU, the GPU and the NPU when it opens a model and chooses how to run it: the whole model in memory when it fits; when a mixture of experts is larger than the RAM, the experts each token needs read from the NVMe SSD and the frequent ones kept in memory; a GPU and Intel’s NPU used where they are faster. On a laptop with 32 GB (Core Ultra 9 185H), Qwen3-Next-80B, 48 GB, writes at 26.4 tok/s, where llama.cpp manages 3.0, under the same conditions wherever possible.

**In the chat:**

* a folder of yours as its workspace: your documents (PDF, Word, Excel, PowerPoint, LibreOffice, EPUB) searched before each question, the ones used named;
* artifacts like Claude’s - HTML pages, React apps with charts, Mermaid diagrams, formulas - beside the chat, in a frame without network or access to Brebus;
* Python in a sandbox, web and data services and your own MCP servers, asking before anything is written;
* OpenAI-, Ollama- and Anthropic-compatible APIs for other programs.

[![brebus-mortgage-2026-11-16](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/8/8/889ad5faa7158a4a62553b2ab279969ae041fe6f_2_690x326.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/8/889ad5faa7158a4a62553b2ab279969ae041fe6f.png "brebus-mortgage-2026-11-16")

In the picture: Qwen3-30B-A3B in Brebus made a mortgage calculator as a React artifact; 250,000 at 3.5% over 25 years gives 1,251.56 a month, as it should.\*

<https://github.com/prabanta-dev/janas> · release: <https://github.com/prabanta-dev/janas/releases/tag/v2026.11.16>

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/brebus-the-models-of-this-hub-on-your-own-computer-in-an-app-written-in-c/191939)
