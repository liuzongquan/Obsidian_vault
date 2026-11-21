---
title: "Code Mode is an experimental new feature in Claude Code that can improve both speed and context effi..."
source: "Addy Osmani(@addyosmani)"
category: "人工智能"
score: 80
published: "2026-11-22T03:52:31+08:00"
link: "https://x.com/addyosmani/status/2124229492248019362"
tags: ["Claude Code", "Code Mode", "多步工具调用"]
---

# Code Mode is an experimental new feature in Claude Code that can improve both speed and context effi...

Addy Osmani 介绍 Claude Code 实验性功能 Code Mode：Claude 通过编写并运行 JavaScript 并行执行多步工具调用，提升速度与上下文效率，并支持最长两小时后台任务。

[阅读原文](https://x.com/addyosmani/status/2124229492248019362)

## 内容

Code Mode is an experimental new feature in Claude Code that can improve both speed and context efficiency when Claude needs to orchestrate multiple steps. Try it out and let us know what you think!  
  
It enables Claude to perform multi-step tool calls by writing and running JavaScript. Rather than calling one tool at a time (e.g. Bash, Read, or Edit) and waiting to see the result before deciding what to do next, Code Mode allows Claude to write a simple script to run multiple commands in parallel, passing arguments and filtering outputs for subsequent tool calls to reduce context.  
  
I'm excited about this work because Code Mode enables more efficient and streamlined multi-step coding flows. For example, rather than passing large amounts of raw search data into the context window or having to make a large number of sequential calls to perform the same refactoring across dozens of files, Claude can orchestrate these tasks programmatically in a single pass.   
  
Still, you will be able to interact with Claude as normal through natural prompts. And if you ever need to see the exact JavaScript that Claude generated, you can always use Ctrl+O to expand the collapsed Code rows in the transcript viewer.  
  
One of the most exciting practical improvements from Code Mode is its ability to perform long-running operations, like running test suites or complex builds, as background processes. When Code Mode is running in either auto or bypassPermissions mode, scripts can run in the background for up to two hours. You can continue to interact with Claude and perform other work within the same session. The /tasks command provides complete transparency and control over background scripts.  
  
Each tool call that is generated within a script is still governed by your current deny and ask permission policies, sandbox constraints, and PreToolUse hooks. Hooks can even be defined specifically for the REPL tool to inspect the generated JavaScript before running, or redact sensitive tokens from the output before reading it into the context.   
  
To enable Code Mode, just start your session with CLAUDE\_CODE\_EXPERIMENTAL\_CODE\_MODE=1 claude or set the environment variable in your ~/.claude/settings.json file.  
  
Give it a try by running multi-file audits, batch edits, or any type of parallel search-and-filter operation. Code Mode is experimental and the team is actively iterating on it, so please run /feedback in your terminal to let us know what works well and where you hit any edges.   
  
Hope it's helpful!

![ClaudeDevs](https://pbs.twimg.com/profile_images/2044472418815893504/xf14RxM8_normal.png)

ClaudeDevs@ClaudeDevs

Check out Code Mode, a new, experimental way for Claude Code to work with tools. Claude writes scripts that chain your tools together in sophisticated ways, and it can answer you while long commands are still running.   
  
Opt in with CLAUDE\_CODE\_EXPERIMENTAL\_CODE\_MODE=1 [code.claude.com/docs/en/code-m…](http://code.claude.com/docs/en/code-mode)

[🔗 View Quoted Tweet](https://x.com/ClaudeDevs/status/2122801681939234950)

💬41🔄8❤️191👀9070📊56
