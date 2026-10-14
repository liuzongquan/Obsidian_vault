---
title: "Anthropic 的这篇 《Redesigning source control at Anthropic》 很值得一看：\nhttps://t.co/Ah6MIcHT74\n\n它们遇到的问题是：\n5 ..."
source: "Viking(@vikingmute)"
category: "人工智能"
score: 76
published: "2026-10-14T15:27:10+08:00"
link: "https://x.com/vikingmute/status/2110271179663761499"
tags: ["Anthropic", "Scion", "源码控制"]
---

# Anthropic 的这篇 《Redesigning source control at Anthropic》 很值得一看：
https://t.co/Ah6MIcHT74

它们遇到的问题是：
5 ...

KOL解读Anthropic重构源码控制系统Scion，支撑日均3万次Agent合并。

[阅读原文](https://x.com/vikingmute/status/2110271179663761499)

## 内容

Anthropic 的这篇 《Redesigning source control at Anthropic》 很值得一看：  
[anthropic.com/engineering/re…](https://www.anthropic.com/engineering/redesigning-source-control)  
  
它们遇到的问题是：  
5 月平均每天合并约 2 500 次，到 9 月已超过每天 30000 次 单仓库 monorepo 规模太大，有 100 G ，每天仅 CI 就要做约 2500 万次 checkout，流量非常大  
  
所以重新设计了 Scion，不是 Git 的替代，适合超大 monorepo + 大量 Agent 写代码的场景  
  
客户端不用自己存完整仓库  
  
客户端-服务器不对称设计，服务器干重活，客户端维护有限对象缓存，工作副本等等  
  
支持水平扩展，数据分散存在多台机器上，没有任何一台机器需要存下完整仓库。封装了完整的一个源码控制服务，所有查询都通过 API 暴露，很多 CI/工具甚至不需要本地仓库   
  
可以收藏好好看看

💬2🔄0❤️3👀395📊3
