---
title: "MCP-warden local credential broker so AI agents never see your secrets"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 65
published: "2026-10-26T17:57:32+08:00"
link: "https://news.ycombinator.com/item?id=50241410"
tags: ["MCP-warden", "凭据代理", "密钥隔离"]
---

# MCP-warden local credential broker so AI agents never see your secrets

开发者发布本地凭据代理mcp-warden，让AI Agent通过代理调用工具而不接触密钥。

[阅读原文](https://news.ycombinator.com/item?id=50241410)

## 内容

I got tired of pasting GitHub PATs, Stripe keys and DB passwords into Claude Code / Cursor MCP configs. One prompt injection or a leaked chat and they’re gone.
So I built mcp-warden — a local-first credential broker for the Model Context Protocol.
How it works:
• You store the secret once in the OS keychain
• You define scoped presets (e.g. github-read, stripe-charges)
• The agent calls high-level tools (proxy\_http, ssh\_exec, db\_query)
• mcp-warden injects the credential server-side and returns only the result
The agent’s context never contains the secret. Allow-list validation runs before credential injection. Sensitive actions can require approval (desktop notification, TUI, or Telegram). Everything is logged locally.
Works with Claude Code, Cursor, Codex, Cline and any other MCP client. Written in Rust, Apache-2.0, fully local.

Happy to answer questions about the threat model or how people are currently handling secrets with agents.

---

Comments URL: <https://news.ycombinator.com/item?id=50241410>

Points: 1

# Comments: 0
