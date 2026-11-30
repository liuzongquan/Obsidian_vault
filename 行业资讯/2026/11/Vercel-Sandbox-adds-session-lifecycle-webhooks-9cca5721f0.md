---
title: "Vercel Sandbox adds session lifecycle webhooks"
source: "Vercel News"
category: "行业资讯"
score: 74
published: "2026-11-30T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks"
tags: ["Vercel Sandbox", "会话webhook", "Agent超时续期"]
---

# Vercel Sandbox adds session lifecycle webhooks

Vercel Sandbox新增会话生命周期webhook，会话就绪、临近超时或停止时通知，可用于延长Agent会话或触发清理。

[阅读原文](https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks)

## 内容

[Vercel Sandbox](https://vercel.com/docs/sandbox) now sends webhooks when a sandbox session is ready, is approaching its timeout, or is stopped. Use these notifications to update application state, decide whether to extend an agent session, or trigger cleanup.

Subscribe to `sandbox.session.started`, `sandbox.session.expiring`, and `sandbox.session.stopped` in your team's [webhook settings](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings%2Fwebhooks). Each event includes sandbox and session details, so your backend can identify the affected session. Stopped events include the stop reason (`requested`, `snapshot`, `timeout`, `exited`, or `error`) and the session's duration, active CPU time, and network transfer.

Vercel sends `sandbox.session.expiring` 1 minute before a session times out, or the time configured by `expiryNotificationLeadTime`. Each time you extend the session, you get a new warning 1 minute before the new timeout.

Inside a verified webhook handler, inspect a stopped session:

An event can be delivered more than once, so key your handler on the session ID, and on `sandbox.expiresAt` for expiring events.

Agents can subscribe to the same events through [Vercel MCP](https://vercel.com/changelog/vercel-mcp-now-supports-mcp-events). An agent that creates a sandbox can listen for `sandbox.session.expiring` and call [`extend_session_timeout`](https://vercel.com/docs/agent-resources/vercel-mcp/tools/sandboxes/extend_session_timeout) to keep the session running.

### Keep agent sessions running with Sandbox lifecycle events and Workflow SDK

A workflow can wait on lifecycle events and extend its sandbox session while the agent is still working, without polling.

Learn more in the [Sandbox lifecycle webhooks documentation](https://vercel.com/docs/sandbox/lifecycle-webhooks).

[Read more](https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks)
