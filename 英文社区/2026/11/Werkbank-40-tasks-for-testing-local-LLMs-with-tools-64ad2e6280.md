---
title: "Werkbank: 40 tasks for testing local LLMs with tools"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-16T18:02:52+08:00"
link: "https://discuss.huggingface.co/t/werkbank-40-tasks-for-testing-local-llms-with-tools/191927"
tags: ["Werkbank", "本地LLM", "工具调用"]
---

# Werkbank: 40 tasks for testing local LLMs with tools

作者发布Werkbank，用40个确定性校验任务测试本地模型的工具调用能力与成本。

[阅读原文](https://discuss.huggingface.co/t/werkbank-40-tasks-for-testing-local-llms-with-tools/191927)

## 内容

Hi everyone!

I built “Werkbank” as a hobby project, mostly for fun and the experience and partly because I wanted something between ad hoc prompts and a large benchmark suite for my local setup.

A lot of benchmarks already cover multi-step tool use. What I wanted was a small set of controlled tasks with deterministic checks of the final state, code or answer, rather than an LLM judge, plus time and token costs per solved task without having to spend 3 days to run a single seed.

Werkbank has 40 fixed, synthetic tasks, leaning toward the harder end, especially in the Full set. My initial tests include GB10 nad RTX 6000 hardware. Results try to describe the whole setup, including runtime and quantization, not just the model.

If you have some time and inference to spare, I’d be happy if you gave it a try on your own setup. Would love to hear how it goes and what you think of the tasks.

(reposted here from Nvidia Forum) ![:slight_smile:](https://emoji.discourse-cdn.com/apple/slight_smile.png?v=16 ":slight_smile:")

3 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/werkbank-40-tasks-for-testing-local-llms-with-tools/191927)
