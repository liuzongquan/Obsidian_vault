---
title: "从五月到九月， Anthropic 每天合并代码变更从 2,500  到超过 30,000 个。为人类规模构建的 infra 成了瓶颈。\n\n面向 code agent 的 infra长什么样？\n\nAn..."
source: "马东锡 NLP(@dongxi_nlp)"
category: "人工智能"
score: 70
published: "2026-10-14T08:13:38+08:00"
link: "https://x.com/dongxi_nlp/status/2110162075544600721"
tags: ["Anthropic", "合并量增长", "Agent基建"]
---

# 从五月到九月， Anthropic 每天合并代码变更从 2,500  到超过 30,000 个。为人类规模构建的 infra 成了瓶颈。

面向 code agent 的 infra长什么样？

An...

转述Anthropic数据：日合并代码变更从5月2500升至9月超3万，主张面向Agent的infra需服务端中心、API驱动。

[阅读原文](https://x.com/dongxi_nlp/status/2110162075544600721)

## 内容

从五月到九月， Anthropic 每天合并代码变更从 2,500 到超过 30,000 个。为人类规模构建的 infra 成了瓶颈。  
  
面向 code agent 的 infra长什么样？  
  
Anthropic 在这篇博客里其实已经给出了比较具体的答案：  
  
不再假设客户端是人，它不再优化笔记本上的离线体验和人类逐条审 PR。  
  
面向 agent 的 infra 会更服务端中心、API 驱动、稀疏访问、高吞吐、强治理。优化目标是“成千上万个始终在线的 agent 同时读写、合并、测试、落地代码”的场景。

![Anthropic](https://pbs.twimg.com/profile_images/1798110641414443008/XP8gyBaY_normal.jpg)

Anthropic@AnthropicAI

New on our Engineering blog: Creating in-house source control.   
  
In May, we merged around 2,500 code changes per day. In September, we merged more than 30,000 per day. As a result, we became bottlenecked by developer infrastructure built for human (rather than agent) scale.   
  
Here, we share how we built a new version control system—and fully migrated our monorepo from git—in five months: [anthropic.com/engineering/re…](https://www.anthropic.com/engineering/redesigning-source-control)

[🔗 View Quoted Tweet](https://x.com/AnthropicAI/status/2110047081414987957)

💬0🔄0❤️13👀2986📊3
