---
title: "Vercel Sandbox commands now support stdin"
source: "Vercel News"
category: "行业资讯"
score: 62
published: "2026-10-26T14:00:00+08:00"
link: "https://vercel.com/changelog/vercel-sandbox-commands-now-support-stdin"
tags: ["Sandbox", "stdin", "SDK"]
---

# Vercel Sandbox commands now support stdin

Vercel Sandbox 命令支持标准输入，可向运行中进程写入数据，适配 stdio 型 MCP 服务。

[阅读原文](https://vercel.com/changelog/vercel-sandbox-commands-now-support-stdin)

## 内容

[Vercel Sandbox](https://vercel.com/sandbox) now lets you send input to running commands through standard input (stdin). Use it to exchange messages with stdio MCP servers such as [agent-browser](https://github.com/vercel-labs/agent-browser#mcp-server), or send data to other command-line programs while they run.

In the TypeScript SDK, set `stdin: true` and `detached: true` in `runCommand()`. Use `writeStdin()` to send input and `closeStdin()` when you’re done:

You can also set `stdin` to a Node.js readable stream, such as `process.stdin`. The SDK forwards the stream’s data and closes the command’s standard input when the stream ends.

In the Python SDK, set `stdin=subprocess.PIPE` and send input with `server.stdin.send()`. Call `communicate()` to close stdin, collect remaining output, and wait for the process to exit:

For commands that receive all their input at once, you can pass `input` directly to Python’s `run_process()`.

Read the [Sandbox documentation](https://vercel.com/docs/sandbox/sdk-reference#writestdin) to get started.

[Read more](https://vercel.com/changelog/vercel-sandbox-commands-now-support-stdin)
