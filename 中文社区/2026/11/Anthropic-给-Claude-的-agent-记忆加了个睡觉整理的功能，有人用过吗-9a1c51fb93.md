---
title: "Anthropic 给 Claude 的 agent 记忆加了个睡觉整理的功能，有人用过吗"
source: "V2EX · Claude"
category: "中文社区"
score: 65
published: "2026-11-09T17:17:34+08:00"
link: "https://www.v2ex.com/t/1255621#reply1"
tags: ["Dreams API", "Agent记忆", "Managed Agents"]
---

# Anthropic 给 Claude 的 agent 记忆加了个睡觉整理的功能，有人用过吗

V2EX用户讨论Anthropic Managed Agents的Dreams API，可在会话间整理纠正Agent记忆。

[阅读原文](https://www.v2ex.com/t/1255621#reply1)

## 内容

刷到 Anthropic 前几天发的一篇讲 agent 记忆的文章，Managed Agents 里还开了个 Dreams API ，目前是 research preview 。

大概意思是在两次会话之间，让模型回头翻之前的记录，把记错的笔记改掉，重复的合并掉。文章里举了个例子，Claude 玩宝可梦的时候把宝可梦中心的位置记错了，一直卡在月见山出不去，整理完笔记以后才走出来。

他们还发现，在提示词里规定模型只记失败经验，记忆带来的提升反而变小了，还不如让它自己判断该记什么。

你们做 agent 记忆的时候会回头再整理一遍吗，有没有被它记错的东西坑过
