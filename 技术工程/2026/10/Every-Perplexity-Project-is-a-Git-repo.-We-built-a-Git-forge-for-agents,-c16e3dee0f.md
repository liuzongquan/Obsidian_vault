---
title: "Every Perplexity Project is a Git repo. We built a Git forge for agents, without the GitHub bloat, s..."
source: "Aravind Srinivas(@AravSrinivas)"
category: "技术工程"
score: 85
published: "2026-10-13T04:09:52+08:00"
link: "https://x.com/AravSrinivas/status/2109738344011972893"
tags: ["Perplexity", "Git forge", "Agent沙箱"]
---

# Every Perplexity Project is a Git repo. We built a Git forge for agents, without the GitHub bloat, s...

Perplexity CEO称每个Project是Git仓库，为Agent自建Git forge，提交冲突率低于2%，ls/grep检索准确率63%胜过语义搜索37%。

[阅读原文](https://x.com/AravSrinivas/status/2109738344011972893)

## 内容

Every Perplexity Project is a Git repo. We built a Git forge for agents, without the GitHub bloat, since no human has to approve anything.  
  
Each agent gets its own short-lived sandbox and commits to a shared repo on S3. Fewer than 2% of submissions collide.  
  
Agents search with plain `ls` and `grep`. That beats semantic search 63% vs 37% on answer accuracy for financial document analysis.

![Perplexity](https://pbs.twimg.com/profile_images/2009310641165660160/XArF3_Ib_normal.jpg)

Perplexity@perplexity\_ai

This is how we built the filesystem behind Perplexity Projects as a Git forge for agents.  
  
Each agent works in its own sandbox and commits to a shared repository where people and other agents can build on its work across sessions.  
  
Read more: [perplexity.ai/hub/blog/build…](https://www.perplexity.ai/hub/blog/building-shared-workspaces-for-people-and-agents)

![Tweet Image](https://pbs.twimg.com/media/HUcvT55aEAAKiTk.png)

[🔗 View Quoted Tweet](https://x.com/perplexity_ai/status/2109706972723609733)

💬8🔄2❤️25👀2653📊7
