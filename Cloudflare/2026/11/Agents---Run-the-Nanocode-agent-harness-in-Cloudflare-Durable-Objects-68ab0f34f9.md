---
title: "Agents - Run the Nanocode agent harness in Cloudflare Durable Objects"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 68
published: "2026-11-09T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-09-nanocode-on-workers/"
tags: ["Nanocode", "Durable Objects", "编码Agent"]
---

# Agents - Run the Nanocode agent harness in Cloudflare Durable Objects

Nanocode编码Agent的Rust引擎以WASM形式运行在Cloudflare Durable Objects，支持会话持久与中断恢复。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-09-nanocode-on-workers/)

## 内容

You can now run [Nanocode ↗︎](https://github.com/gakonst/nanocode) coding agents in [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/), with persistent session history and recovery after interruptions.

Nanocode's Rust engine runs as WebAssembly and implements Codex and Claude Code prompt and tool conventions. Its Cloudflare host saves turn progress and tool results in SQLite and uses alarms to resume pending work. The Nanocode project maintains the host independently of Cloudflare; it does not require the Agents SDK.

Start with the [reference Worker ↗︎](https://github.com/gakonst/nanocode-cloudflare-durable) and follow [Nanocode on Workers](https://developers.cloudflare.com/agents/harnesses/nanocode/) for setup, models, and recovery limits.
