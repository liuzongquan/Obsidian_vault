---
title: "Show HN: A free creative suite, built in Rust, for AI collaboration"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 65
published: "2026-11-24T00:17:11+08:00"
link: "https://news.ycombinator.com/item?id=50614327"
tags: ["CadYam", "Rust", "MCP服务器"]
---

# Show HN: A free creative suite, built in Rust, for AI collaboration

团队发布 Rust 编写的桌面创意设计工具 CadYam，通过本地 MCP 服务器让 AI Agent 与人协同完成同一项目。

[阅读原文](https://news.ycombinator.com/item?id=50614327)

## 内容

Hi HN, I'm Nadia, one of the makers of CadYam. My cofounder Jared is here to answer questions as well.

CadYam is a desktop design app built for a person and an AI agent to work on the same project: a CAD drawing, a video, an interior design plan, a data analysis, etc. You can sketch something by asking it to your agent and drop a pin on a specific place to ask for changes.

We built this after a lot of frustration trying to learn traditional CAD tools, which have a steep learning curve and take a lot of time and effort before you can build anything complex. With CadYam, the agent can do the work for you with your guidance or teach you how to use the app if you'd like to do some manual work yourself, so you also don't always need the agent.

The agent's changes show up as a preview you iterate on with natural language. No technical skills required to use it. You can watch a short demo (under a minute) at <https://youtu.be/NbA28Pshxyo> or click around some demo exports in your browser without installing anything: <https://codeyam-ai.github.io/cadyam-exports/>

We were also inspired by the HN threads about creative tools rebuilt in Rust, e.g. discussed in this HN thread: <https://news.ycombinator.com/item?id=49959605>

Some technical details:

- CadYam is written in Rust and runs a local MCP server. Agents connect to it and use the same commands you do, so they can drive almost everything in the app. CadYam has instructions for connecting a range of agents.

- We built CadYam with CodeYam (codeyam.com), a product we developed for building software with AI. It lets us develop quickly while keeping the app well organized and well tested. We're shipping about two dozen fixes and features a day (more than 600 in the last month), so feature suggestions and bug reports are welcome and should get fixed quickly.

- The app is currently free for macOS, Windows, and Linux. It probably won't be free forever, but if we do charge, it will be a small amount. It's inexpensive for us to develop, and it doubles as a demo of what you can build with CodeYam.

We'd love for you to try it and share your feedback.

---

Comments URL: <https://news.ycombinator.com/item?id=50614327>

Points: 5

# Comments: 3
