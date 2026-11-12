---
title: "BREAKPOINT — Experimenting with AI Agent Containment and Recovery"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-12T20:29:24+08:00"
link: "https://discuss.huggingface.co/t/breakpoint-experimenting-with-ai-agent-containment-and-recovery/191780"
tags: ["BREAKPOINT", "Agent隔离", "越权检测"]
---

# BREAKPOINT — Experimenting with AI Agent Containment and Recovery

开发者实验AI Agent越权访问检测与隔离恢复机制，含行为追踪与Windows沙箱网络隔离。

[阅读原文](https://discuss.huggingface.co/t/breakpoint-experimenting-with-ai-agent-containment-and-recovery/191780)

## 内容

![2653](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/7/974ec05bafe5b7d2457bbf9f835f7c014416c44a.gif)

I recently wrapped up a security experiment called BREAKPOINT, part of my Sandbox Memory Mad Labs. It started with a simple question: what happens when an AI agent tries to access something it shouldn’t? So I started experimenting with ways to detect unauthorized actions, deny access, contain the agent and keep a record of what happened. But I didn’t want the system to just shut everything down. We also experimented with redirecting an agent back to its original task. In our controlled tests, an agent made an unauthorized request, received feedback, corrected its request and continued working. More serious violations resulted in containment. That was probably one of my favorite parts of the project.

**We** also worked on behavior tracking, evidence verification and later experimented with network isolation using Windows Sandbox. I built this with AI assistance, doing a lot of testing, breaking things, fixing them and learning along the way. It’s not a finished security product, just an experiment that taught me lot. BREAKPOINT is frozen for now while I move on to other projects. Curious if anyone else has been experimenting with AI agent containment or recovery and what approaches you’ve tried.

I also made a short AI-generated video to show the idea in action. Figured it would be more fun than just explaining it with code.

Repository
[bravoshift/-breakpoint-pocket-sentinel](https://github.com/bravoshift/-breakpoint-pocket-sentinel)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/b/6/b6b6bebcd260572b115e1a6e1b066155b6bf6071_2_690x344.png)

### [GitHub - bravoshift/-breakpoint-pocket-sentinel: Experimental AI agent security system for...](https://github.com/bravoshift/-breakpoint-pocket-sentinel)

Experimental AI agent security system for detecting unauthorized actions, enforcing access controls, containing agents, and verifying forensic evidence.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/breakpoint-experimenting-with-ai-agent-containment-and-recovery/191780)
