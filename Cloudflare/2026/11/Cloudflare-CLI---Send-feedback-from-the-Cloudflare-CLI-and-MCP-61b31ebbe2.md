---
title: "Cloudflare CLI - Send feedback from the Cloudflare CLI and MCP"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-11-23T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-23-agent-feedback/"
tags: ["Cloudflare CLI", "MCP", "反馈提交"]
---

# Cloudflare CLI - Send feedback from the Cloudflare CLI and MCP

Cloudflare CLI 新增 cf feedback 命令，接入 MCP 的编码 Agent 可通过 submit_feedback 工具直接提交缺陷与反馈。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-23-agent-feedback/)

## 内容

Send bug reports, feature requests, and feedback about where you got stuck
directly to Cloudflare.

Sign in with `cf auth login` or set `CLOUDFLARE_API_TOKEN`, then use
`cf feedback` with a short note.

```
cf feedback "The deploy output did not identify the selected environment"
```

Coding agents connected to the Cloudflare API Model Context Protocol (MCP)
server can use the `submit_feedback` tool. The tool requires a `message`,
`type`, and `impact`. It accepts optional details such as the task and the
expected and actual results. Both options return a submission ID you can share.

For examples and the diagnostic details included in CLI reports, refer to
[Agent feedback](https://developers.cloudflare.com/cf/agent-feedback/).
