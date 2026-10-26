---
title: "Codex 的记忆功能原来还能区分 「生成」 和 「使用」,好像真可以开着试试了。"
source: "V2EX · OpenAI"
category: "中文社区"
score: 66
published: "2026-10-26T07:17:50+08:00"
link: "https://www.v2ex.com/t/1251733#reply4"
tags: ["Codex", "记忆功能", "配置开关"]
---

# Codex 的记忆功能原来还能区分 「生成」 和 「使用」,好像真可以开着试试了。

用户分享Codex记忆开关可拆分为generate_memories与use_memories，按项目控制记忆注入的用法。

[阅读原文](https://www.v2ex.com/t/1251733#reply4)

## 内容

桌面端设置中的 启用 Codex 记忆功能 其实是一个整合开关：对应以下三项，打开后会同时开启。

```
[features]
memories = true # 启用记忆功能

[memories]
generate_memories = true  # 允许当前聊天成为未来记忆的来源
use_memories =  true     # 向当前聊天注入已有记忆
```

## 既然可以区分生成和使用，那感觉好像有点用？

例如在全局配置禁止注入记忆，只生成记忆，这样就能保证项目开发中的聊天都是独立的，不会受之前讨论影响。

```
[features]
memories = true # 启用记忆功能
[memories]
generate_memories = true  # 允许当前聊天成为未来记忆的来源
use_memories =  false     # 不向当前聊天注入已有记忆
```

但是在某些探索、调研、总结、知识库项目中，可以单独设置 `use_memories = true` ,就能达到以下效果：

> 项目 A 在开发过程中积累的信息，有机会在调研类项目聊天中 主动发现和判断 某个工具是否适合 A 。

也可以主动判断是否适合你的整个工作流，感觉和 Chat 聊天差不多了，但又不污染项目开发。之前是担心聊天被污染，现在可以精确控制被"污染"的聊天，只在特定项目中聊天时启用 注入记忆就行。

codex cli 还单独提供了 /memories 开关来控制生成和注入

![](https://i.imgur.com/LjZkJ7I.png)

## 大家伙觉得，这种场景有搞头没？
