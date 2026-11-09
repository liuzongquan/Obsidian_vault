---
title: "Workers, Agents - Run Exo agents on Cloudflare"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 68
published: "2026-11-09T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-09-exo-on-cloudflare/"
tags: ["Exo", "Durable Objects", "Agent部署"]
---

# Workers, Agents - Run Exo agents on Cloudflare

Cloudflare支持在其平台运行Exo Agent，用Durable Objects协调会话、Sandbox执行Linux工具。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-09-exo-on-cloudflare/)

## 内容

You can now run [Exo](https://developers.cloudflare.com/agents/harnesses/exo/) agents on Cloudflare, with Durable Objects coordinating conversations and Cloudflare Sandboxes running Linux tools. Define an agent in Markdown, then use Exo's CLI or HTTP API to run it.

After [deploying the Cloudflare adapter and configuring your Exo provider ↗︎](https://github.com/exoharness/exo/tree/main/exoharness/cloudflare#authentication-and-cli), add an `openai` vault credential and save this definition as `agent.md`:

```
---
harness: basic
model:
  name: gpt-6.1-sol
  credential: openai
---

Help the user with their task.
```

Run the agent against your Cloudflare deployment with Exo's CLI:

```
exo --provider cloudflare agent run --agent-file agent.md
```

The Exo project maintains the Cloudflare adapter independently of Cloudflare. It does not require the Agents SDK.

Follow the [Exo guide](https://developers.cloudflare.com/agents/harnesses/exo/) for architecture, recovery behavior, and upstream setup instructions.
