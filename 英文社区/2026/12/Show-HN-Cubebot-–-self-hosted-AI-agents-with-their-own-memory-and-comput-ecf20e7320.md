---
title: "Show HN: Cubebot – self-hosted AI agents with their own memory and computer"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 70
published: "2026-12-01T03:19:16+08:00"
link: "https://news.ycombinator.com/item?id=50704614"
tags: ["Cubebot", "自托管Agent", "持久记忆"]
---

# Show HN: Cubebot – self-hosted AI agents with their own memory and computer

开发者开源Cubebot，可在自建Kubernetes上运行带独立身份、共享记忆和自有容器的AI Agent团队。

[阅读原文](https://news.ycombinator.com/item?id=50704614)

## 内容

Hi HN. I've been building Cubebot for the past few months and wanted to share it here. It's open source (Apache-2.0) and self-hosted. The idea is simple: instead of an AI chat that forgets everything when you close the tab, you get a team of agents that live on your own infrastructure, remember what they learn, and work only with the tools you grant them.

It looks like just another grok bot alternative, and it is indeed! But made to run on k8s and with my opinionated way of using agent platforms.

What each agent gets:

- A name and identity of its own.
- One permanent conversation, with no throwaway sessions.
- A single memory shared across all its chats, rooms and tasks.
- A persistent workspace that survives restarts, upgrades and moving to another machine.
- Its own computer, either a KVM VM or a container, with a terminal, a browser and a desktop you can watch live.

You work with them in a web console that also installs as an app, on desktop and mobile.

What it does today:

- Idle agents sleep, and while they sleep they "dream": they tidy their memory, resolve contradictions and summarize history. You can see exactly what changed.
- Versioned, reusable skills in a shared library, plus a shared knowledge base.
- Talk to one agent, or mention several in a room. Build teams with an org chart.
- Describe an outcome in Tasks, and the orchestrator splits the work across the right agents. Agents message each other, delegate and report back.
- Scheduled routines, a calendar of every agent's runs, and voice calls from the console.
- Any model: Anthropic, OpenAI, Gemini, Grok, OpenRouter, or local ones through Ollama, vLLM or anything OpenAI-compatible. One model per agent, with spend tracked per agent.
- 45 connectors, including GitHub, GitLab, Google, Microsoft 365, Slack, Notion, Linear, Jira, Home Assistant, Proxmox and Prometheus, plus any MCP server. Events from them can trigger agent routines.

On control, since unlimited autonomy is useless in production: per-agent and per-connection grants, human approval for sensitive actions, an encrypted vault for secrets, an audit log, OIDC SSO and S3 backups.

On isolation: the `kvm` runtime uses a small VMM I wrote in Rust and runs each agent in its own VM, so even if an agent installs something malicious, a kernel exploit stays inside the VM. The `container` runtime runs anywhere, including macOS, but it's a weaker boundary, and the installer says so. One honest caveat: the orchestrator starts agents through the host's Docker socket, which is root-equivalent on that machine, so only install it where you'd give that access.

Install is `curl -fsSL <https://cubebot.io/install.sh> | bash`, four questions with defaults. There's also a Helm chart for Kubernetes. The backend is Rust and the frontend is TanStack Start on Bun.

It's still early. The current goal is 100 registered agents with 25 working at once, reliably. I'd love feedback, especially on the security model, on what you'd want an agent like this to do day to day, and on anywhere the install got stuck.

---

Comments URL: <https://news.ycombinator.com/item?id=50704614>

Points: 2

# Comments: 0
