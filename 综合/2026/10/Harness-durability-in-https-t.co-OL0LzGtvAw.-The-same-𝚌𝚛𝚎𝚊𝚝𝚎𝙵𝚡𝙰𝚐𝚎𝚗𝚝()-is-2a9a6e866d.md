---
title: "Harness durability in https://t.co/OL0LzGtvAw.\n\nThe same 𝚌𝚛𝚎𝚊𝚝𝚎𝙵𝚡𝙰𝚐𝚎𝚗𝚝() is now *durabl..."
source: "Guillermo Rauch(@rauchg)"
category: "综合"
score: 80
published: "2026-10-17T06:00:47+08:00"
link: "https://x.com/rauchg/status/2111215808781394329"
tags: ["fx.sh", "libfx", "Agent 持久化"]
---

# Harness durability in https://t.co/OL0LzGtvAw.

The same 𝚌𝚛𝚎𝚊𝚝𝚎𝙵𝚡𝙰𝚐𝚎𝚗𝚝() is now *durabl...

Vercel CEO 介绍 fx.sh 的 createFxAgent 持久化能力，崩溃后可从工具调用处恢复。

[阅读原文](https://x.com/rauchg/status/2111215808781394329)

## 内容

Harness durability in [fx.sh](http://fx.sh).  
  
The same 𝚌𝚛𝚎𝚊𝚝𝚎𝙵𝚡𝙰𝚐𝚎𝚗𝚝() is now \*durable\* on your laptop or in the cloud, via files, Postgres, or Vercel Workflows. Node.js or Bun.  
  
Agents need long-running compute. But they also need to tolerate restarts, redeploys, timeouts, crashes…  
  
Concretely, if a user sends a prompt and then throws their phone into a black hole, we ensure that turn runs to completion. If the process crashes mid-tool-call, it resumes from there.  
  
To this end, 𝚕𝚒𝚋𝚏𝚡 introduces a simple durability adapter API. On Vercel, it leverages all the infra we built for durable workflows and queues, giving you reliability with 1LOC.  
  
This is a critical aspect of production-grade agents (and something all [@eve](https://x.com/eve) agents also get out of the box). Next, we'll show you how we bring the same durability to Pi, OpenCode, and even your own custom harnesses.

![Pranit](https://pbs.twimg.com/profile_images/2086719570862034944/4TvSh04K_normal.jpg)

Pranit@fazxes

fx v0.0.14  
  
libfx is now durable out of the box. Same API on local, Vercel and DIY.  
  
- Sessions survive crashes, redeploys & timeouts  
- Power cloud agents with ChatGPT & Grok subscriptions  
- Custom providers & local model support in libfx  
- Run multiple libfx agents in one app  
- More control over each libfx session  
- TypeScript types for libfx's public APIs  
- Ported to Zig 0.17  
- Multiple bug fixes & security improvements  
  
[fx.sh/changelog#v0.0…](https://fx.sh/changelog#v0.0.14)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2111202364048728064/vid/avc1/1920x1080/iDnPSLkyb98aTrix.mp4?tag=29)

[🔗 View on Twitter](https://x.com/fazxes/status/2111203466882245119/video/1)

[🔗 View Quoted Tweet](https://x.com/fazxes/status/2111203466882245119)

💬15🔄1❤️52👀3919📊16
