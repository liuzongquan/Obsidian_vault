---
title: "Beta testing Giraffe: test your LLM serving setup against a saved baseline"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-10-26T19:49:13+08:00"
link: "https://discuss.huggingface.co/t/beta-testing-giraffe-test-your-llm-serving-setup-against-a-saved-baseline/191032"
tags: ["Giraffe", "LLM服务测试", "开源工具"]
---

# Beta testing Giraffe: test your LLM serving setup against a saved baseline

开源工具Giraffe招募测试，对OpenAI兼容LLM端点做基准对比，检查延迟、正确性、JSON与工具调用行为。

[阅读原文](https://discuss.huggingface.co/t/beta-testing-giraffe-test-your-llm-serving-setup-against-a-saved-baseline/191032)

## 内容

You change a batching setting, upgrade your inference server, or switch a model. The endpoint still answers a prompt, but the question is: does it still handle your workload properly?

I’m building **Giraffe**, an open-source tool that tests existing OpenAI-compatible LLM endpoints and compares results with a saved baseline.

It checks things like:

* Response times and streaming pauses under load.
* Answer correctness against expected values.
* Structured JSON and tool-call behavior.
* How short requests behave when long prompts arrive.

There’s a CLI and a local browser UI.

**I’m looking for beta testers. If you run local or self-hosted LLMs, try Giraffe and let me know what works, what breaks, and what’s confusing.**

Get started: [github.com/0dust/giraffe](https://github.com/0dust/giraffe)

Feedback and questions: [Join the Discord](https://discord.gg/GBefPbWebr)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/beta-testing-giraffe-test-your-llm-serving-setup-against-a-saved-baseline/191032)
