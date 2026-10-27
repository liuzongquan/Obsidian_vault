---
title: "HarnessAgent now supports image inputs for all harness adapters"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-10-27T08:00:00+08:00"
link: "https://vercel.com/changelog/harness-agent-image-inputs"
tags: ["HarnessAgent", "图像输入", "AI SDK"]
---

# HarnessAgent now supports image inputs for all harness adapters

AI SDK的HarnessAgent支持全部适配器接收图像输入，可图文混合传入。

[阅读原文](https://vercel.com/changelog/harness-agent-image-inputs)

## 内容

The AI SDK `HarnessAgent` layer now accepts image inputs across every harness adapter.

Pass images alongside text in the standard AI SDK message format: a `content` array mixing `{ type: 'text' }` and `{ type: 'file' }` parts.

Image input is processed by the harnesses' underlying vision models and supported across all available adapters: Claude Code, Cline, Codex, Cursor, Deep Agents, fx, GitHub Copilot, Grok Build, OpenCode, Pi.

Read the [`HarnessAgent` image inputs documentation](https://ai-sdk.dev/docs/ai-sdk-harnesses/harness-agent#image-inputs) to get started.

[Read more](https://vercel.com/changelog/harness-agent-image-inputs)
