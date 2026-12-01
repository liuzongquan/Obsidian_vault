---
title: "Show HN: GoModel – an open-source AI gateway – LiteLLM alternative"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 72
published: "2026-12-01T22:24:52+08:00"
link: "https://news.ycombinator.com/item?id=50715415"
tags: ["GoModel", "AI网关", "LiteLLM替代"]
---

# Show HN: GoModel – an open-source AI gateway – LiteLLM alternative

开源 AI 网关 GoModel 更新，加入 MCP 代理、护栏与兼容 API，称镜像小 17 倍、p50 延迟低 26 倍。

[阅读原文](https://news.ycombinator.com/item?id=50715415)

## 内容

In April 2026 I launched GoModel on HN. GoModel was 4-month-old project those days and nobody used it in prod. I'm grateful for the warm and enthusiastic reactions.

Today GoModel has 145K+ docker pulls, 45+ contributors. Some companies decided to migrate from LiteLLM or OmniRoute.

Wait - what is AI gateway ?
It's software for governing AI - you route all your traffic through it, and you can measure every dollar spend, observe every request, set-up budgets, rate limits, or block anything with guardrails. Also, with an AI gateway you can talk to all providers / models with one dialect - OpenAI-compatible API or Anthropic-compatible API.

What did we ship since April ?
MCP proxy, guardrails, plugin system, messages/Anthropic-compatible api, rate limits, LiteLLM migration command, 25+ new providers, early enterprise version, and more.

This year:
- LiteLLM was compromised two times
- PortkeyAI stopped maintaining the open-source project after being acquired by Palo Alto Networks
- TensorZero stopped operating and return the money to investors

I believe that there is still a huge need for a fast, reliable, AI gateway on the market. Also, I believe that GoModel is the fastest AI gateway on the market with a reasonable set of features as of today. I run an open-source self-reproducible benchmark. Some people ask about it during my first Show HN post (link below).

In comparison to LiteLLM:

- 17x smaller docker image (23 MB vs 396 MB)

- 26x lower p50 latency (gateway overhead)

- consumes 23x less memory

There is still long way ahead, today I'd like to ask - what's stopping you from giving a chance to it in prod? I'd appreciate any feedback

Links:

GitHub: <https://github.com/ENTERPILOT/GoModel/>

April thread: <https://news.ycombinator.com/item?id=47849097>

Benchmark: [https://github.com/ENTERPILOT/ai-gateway-reproducible-benchm...](https://github.com/ENTERPILOT/ai-gateway-reproducible-benchmark)

---

Comments URL: <https://news.ycombinator.com/item?id=50715415>

Points: 2

# Comments: 0
