---
title: "ChatGPT Dot 新玩法：在抖音/B 站收藏视频，自动触发 Dot 讨论"
source: "V2EX · OpenAI"
category: "中文社区"
score: 68
published: "2026-12-06T11:15:16+08:00"
link: "https://www.v2ex.com/t/1262496#reply16"
tags: ["ChatGPT Dot", "MCP Event", "视频转录"]
---

# ChatGPT Dot 新玩法：在抖音/B 站收藏视频，自动触发 Dot 讨论

用户分享通过CLI插件监听抖音/B站收藏夹，自动下载转录并触发MCP事件让ChatGPT Dot讨论视频的工作流。

[阅读原文](https://www.v2ex.com/t/1262496#reply16)

## 内容

## 思路流程图

[![](https://i.imgur.com/xeuMcsm.png)](https://i.imgur.com/xeuMcsm.png)

## 自用场景

以前：在抖音/B 站看完一个视频后，将视频内容重点转述给 Dot 来讨论

后来：自己开发了个 GPT 插件给 Dot 用，我丢个抖音/B 站链接，插件自动下载和转录，然后 Dot 就能拿到文字稿，还能抽帧看视频，继续讨论这个视频内容。

现在：在 抖音/B 站 收藏视频到指定收藏夹后，相关 CLI 插件监听到后进行下载和转录，然后主动触发 MCP Event 事件给 Dot 继续聊这个视频内容。

## 我自己的体验

算是很大程度的解决了我的「收藏无用」情况，遇到感兴趣的即时收藏，即时讨论，即时让 Agent 调研。我感觉我现在最缺的就是信息

## 不知道有没有人跟我差不多的需求和工作流，可以共同讨论下痛点和相关需求。

## 我后续完善后也会开源出来，目前基本是自用的版本。
