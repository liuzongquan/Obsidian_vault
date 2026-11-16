---
title: "How small can an LLM inference engine get? Meet Sprout"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-17T06:54:58+08:00"
link: "https://discuss.huggingface.co/t/how-small-can-an-llm-inference-engine-get-meet-sprout/191951"
tags: ["Sprout", "C语言推理引擎", "GGUF"]
---

# How small can an LLM inference engine get? Meet Sprout

开发者用C写出约2MB的CPU推理引擎Sprout，支持GGUF、AVX2/AVX-512及内置联网检索。

[阅读原文](https://discuss.huggingface.co/t/how-small-can-an-llm-inference-engine-get-meet-sprout/191951)

## 内容

**Note: The Show and Tell category is for sharing and discussing projects, showcasing your Spaces, Models, Datasets and more. We value open-source and technical details over promotional content, so focus** Hey everyone,

Out of curiosity, I started exploring how efficiently language models could run on ordinary CPUs.

I ended up building Sprout, a ~2 MB inference engine written in C, with GGUF support, AVX2 and AVX-512 optimizations, and built-in web research.

I also developed a programming language called Leaf that powers its chat interface.

I’m interested in pushing CPU inference further and would love to hear from people working on similar problems.

What models or hardware should I test next?

Website: <https://grovlet.com/>  
GitHub: [GitHub - grovlet/sprout · GitHub](https://github.com/grovlet/sprout)

[![grovlet-gravatar-dark](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/d/bd7471236fac4c3a1505fc77b5fe9e418db5eb72.svg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/d/bd7471236fac4c3a1505fc77b5fe9e418db5eb72.svg "grovlet-gravatar-dark")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/how-small-can-an-llm-inference-engine-get-meet-sprout/191951)
