---
title: "Luthn: self-hosted shared memory for Codex and Claude Code"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-13T07:05:03+08:00"
link: "https://discuss.huggingface.co/t/luthn-self-hosted-shared-memory-for-codex-and-claude-code/191792"
tags: ["Luthn", "共享记忆", "MCP"]
---

# Luthn: self-hosted shared memory for Codex and Claude Code

开源项目Luthn通过hooks和MCP为Codex与Claude Code提供自托管共享记忆。

[阅读原文](https://discuss.huggingface.co/t/luthn-self-hosted-shared-memory-for-codex-and-claude-code/191792)

## 内容

I’d like to share **Luthn**, an open-source project for sharing project memory between AI agents.

Luthn connects to Codex and Claude Code through their hooks and MCP. After a turn, it collects a bounded capsule of the agent’s final response, classifies and redacts it, and makes permitted context available for later tasks. When a new task starts, the agent can retrieve a small context pack.

The project runs on infrastructure you manage, using Docker and PostgreSQL. It also includes a local operator console for reviewing sensitive-access requests. The goal is to let agents reuse project context while keeping private source material outside their default context.

Repository: [GitHub - JakobSung/Luthn: Self-hosted shared memory and safe context for AI agents. · GitHub](https://github.com/JakobSung/Luthn)

I’m interested in feedback on both the design and the problem itself:

* If you use more than one coding agent, how do you carry project context between them today?
* Would a shared, self-hosted memory layer be useful in your workflow?
* Which parts of the setup or data boundaries would you want to inspect before trying it?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/luthn-self-hosted-shared-memory-for-codex-and-claude-code/191792)
