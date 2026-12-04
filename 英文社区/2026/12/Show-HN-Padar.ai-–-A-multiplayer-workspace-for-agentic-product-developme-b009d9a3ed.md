---
title: "Show HN: Padar.ai – A multiplayer workspace for agentic product development"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 60
published: "2026-12-04T19:16:33+08:00"
link: "https://news.ycombinator.com/item?id=50759296"
tags: ["Padar.ai", "Agent工作区", "协作开发"]
---

# Show HN: Padar.ai – A multiplayer workspace for agentic product development

HN上发布Padar.ai，一个面向Agent时代产品开发的多人工位，支持环境预置、共享工作区与Slack等集成。

[阅读原文](https://news.ycombinator.com/item?id=50759296)

## 内容

Hi HN! For the past 3 months I've been building padar.ai - a collaborative product development ADE designed to cut the bottlenecks of developing products in the agentic era.

I started it while working at appolica.com - a Bulgaria-based venture studio. We wanted to solve the bottlenecks that were common across the projects we were working on. After trying out every tool out there, we set out to develop something for our own use case, which I think many other early-stage product companies share.

Here are some of the use cases we cover:

- you define your project's environment once: a Dockerfile for the tooling, per-user .env file management, GitHub/Linear/Jira/Slack connections, etc. The UX is designed so non-technical people can collaborate more easily with technical ones.

- workspaces boot in <10s, on Padar cloud or locally on your Mac, with the whole environment set up and running. We also offer a solution that lets you self-host your own cloud for your team to use.

- shared Docker volumes via copy-on-write let you seed every workspace with a database of up to 100GB. Any change you make to the DB is isolated to your workspace, and only the "diff" counts on disk.

- workspaces can be shared with other users (read or write permissions). They jump into the same agent chats and see the same preview environment. When they message the agent, it uses your subscription, but we gate access to your MCP connectors, and the agent turn uses the prompter's Linear/Jira/GitHub accounts. For example, if another user works in your chat but commits the work via the agent, their account will be used to commit and push to GitHub.

- the connection to workspaces happens via Tailscale, which also lets us forward ports from the remote environment to your local machine, so you can preview localhost:3000 as you normally would with a locally running stack.

- work can be started via the app or the Slack, Linear & Jira integrations. Just tag the bot in Slack and a workspace spins up with access to your environment. It can send screenshots of the implementation and test it end to end.

- On PRs you can post a deeplink to the workspace which lets the reviewer join the chat with all the context and review the decisions made by prompting the agent.

- We also have a 'data flow preview' mode which lets you check a PR's changes visually. For that we use <https://likec4.dev>.

Here is some info about the tech behind it:

- On macOS, workspaces are started inside a single OrbStack VM (separated by namespaces) to isolate the sandboxed environment from your device. These workspaces are also multiplayer, and people you have shared them with can join.

- In our cloud we use a fleet of bare-metal servers from Hetzner, which have access to /dev/kvm. Each workspace starts in a QEMU microVM, and inside it we run the Docker runtime and manage the Docker volume copy-on-write functionality.

- Inside the microVMs we use Linux namespaces & user groups to separate our daemon from your sandboxed environment, so that we can authorize actions from it. No credentials are stored on the microVM disk: everything is encrypted at rest in our control plane and deleted from microVM RAM the moment it has been used.

---

Comments URL: <https://news.ycombinator.com/item?id=50759296>

Points: 2

# Comments: 0
