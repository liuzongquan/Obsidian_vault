---
title: "𝚟𝚎𝚛𝚌𝚎𝚕 𝚋𝚘𝚊𝚛𝚍 has no heavyweight or opinionated UI. It's infra not product. I love the \"he..."
source: "Guillermo Rauch(@rauchg)"
category: "综合"
score: 70
published: "2026-11-20T01:29:54+08:00"
link: "https://x.com/rauchg/status/2123468825538789380"
tags: ["Vercel Board", "Agent基础设施", "headless Slack"]
---

# 𝚟𝚎𝚛𝚌𝚎𝚕 𝚋𝚘𝚊𝚛𝚍 has no heavyweight or opinionated UI. It's infra not product. I love the "he...

Vercel CEO称Vercel Board定位为Agent基础设施而非UI产品，可作Agent状态管理层。

[阅读原文](https://x.com/rauchg/status/2123468825538789380)

## 内容

𝚟𝚎𝚛𝚌𝚎𝚕 𝚋𝚘𝚊𝚛𝚍 has no heavyweight or opinionated UI. It's infra not product. I love the "headless Slack" for agents analogy, because UI is free now.  
  
You can generate and deploy the ideal "factory interface" for each usecase. A security team will focus on vulnerability counts, SEV classifications, confirmed vs unconfirmed.  
  
I've seen internal factories at Vercel built on Board that are just TUIs. Or mostly managed via a Slack agent, and you just focus on the outcomes and giving feedback to the agents.   
  
The board is like the Redux state manager of your agents. It's foundational.

![Malte Ubl](https://pbs.twimg.com/profile_images/1612178950775799808/BXN2OAjW_normal.jpg)

Malte Ubl@cramforce

How my software factories use Vercel Board:  
  
1. Vulnerability fixing factory:  
  
- We're syncing Linear tickets into the board as tasks  
- Nudging devs for approvals is a big part of getting things merged, so those are tracked on the board to prevent over-nudging  
- Inbound messages (comments on GH, Linear, replies to nudges) from devs are put on the board and processed by a dedicated agent to determine future actions  
- A needs-you board is used for agents to ask questions to the factory owners  
- Agents running on Vercel Sandboxes use a comms channel to communicate and give each other tasks. E.g. there is a dedicated agent that makes sure PRs stay green over time.  
- The board data is mined for a gamification dashboard (Thanks to [@vvoyer](https://x.com/vvoyer) for being number 1)  
  
2. New secret project factory  
  
- This is a project focused on agent swarm hill-climbing  
- All agents log their decisions to a central board for knowledge sharing  
- When agents develop a hypothesis for an improvement as part of their work, they post it to the board for other agents to pick up  
- Each sandboxes log files are posted to the board and full agent traces are attached so that post-mortem debugging is fruitful  
- The factory has a daily run where it inspects the logs and traces to improve its own behavior  
- I'm currently interacting with the factory from claude, but all the sandboxes run fx. This type of inter-harness comms is just completely seamless with the board.  
- And much more. Screenshot attached over how the board is visualized.  
  
Notably, this is all prompted together and works just great. The agents just love using the board and the emergent behavior is delightful  
  
[vercel.com/blog/introduci…](https://vercel.com/blog/introducing-vercel-board)

![Tweet Image](https://pbs.twimg.com/media/HXf65P9aEAEZPXf.jpg)

[🔗 View Quoted Tweet](https://x.com/cramforce/status/2123442758606352420)

💬35🔄4❤️75👀7727📊34
