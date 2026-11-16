---
title: "Gemma got 10/12 answers right, but none of its raw replies parsed as JSON"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-16T18:23:29+08:00"
link: "https://discuss.huggingface.co/t/gemma-got-10-12-answers-right-but-none-of-its-raw-replies-parsed-as-json/191931"
tags: ["Gemma", "JSON输出", "Ollama"]
---

# Gemma got 10/12 answers right, but none of its raw replies parsed as JSON

用户实测Ollama本地Gemma与Qwen的JSON输出，Gemma全部回复被Markdown代码块包裹。

[阅读原文](https://discuss.huggingface.co/t/gemma-got-10-12-answers-right-but-none-of-its-raw-replies-parsed-as-json/191931)

## 内容

I ran `gemma4:26b` and `qwen3.8:latest` locally with Ollama on an RTX 4090. I wanted to answer a practical question for Project Driftflare: when a workflow asks for JSON, can the next step use the reply as it comes back?

I used six tasks with fixed answer keys, repeated at seeds 42 and 43. The prompt asked for JSON, with no schema enforcement. Qwen returned 12/12 correct answers that parsed directly. Gemma wrapped all 12 replies in Markdown code fences. Removing the fences recovered 10 correct answers. It missed the same ordering task at both seeds.

I’d be interested in a rerun with Ollama’s structured output enabled. Does it fix the formatting alone, or does the ordering result change too? If you try it, please share your exact model tag, hardware, and both scores. [Project Driftflare](https://projectdriftflare.com)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/gemma-got-10-12-answers-right-but-none-of-its-raw-replies-parsed-as-json/191931)
