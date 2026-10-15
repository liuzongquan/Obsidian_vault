---
title: "非常实用，让 AI 写代码的过程中，实际上可以产生非常多的无用注释，因为 Agent 很喜欢复制已有代码和注释，比如一个临时无害的 workround 类型的注释，会影响之后的 agent 的代码生成..."
source: "Viking(@vikingmute)"
category: "人工智能"
score: 72
published: "2026-10-15T15:49:15+08:00"
link: "https://x.com/vikingmute/status/2110639125636501555"
tags: ["AI编程", "代码注释", "pstack"]
---

# 非常实用，让 AI 写代码的过程中，实际上可以产生非常多的无用注释，因为 Agent 很喜欢复制已有代码和注释，比如一个临时无害的 workround 类型的注释，会影响之后的 agent 的代码生成...

Viking 转述 poteto 观点：AI 编码产生大量无用注释，可用 pstack 的 /no-comments 清理。

[阅读原文](https://x.com/vikingmute/status/2110639125636501555)

## 内容

非常实用，让 AI 写代码的过程中，实际上可以产生非常多的无用注释，因为 Agent 很喜欢复制已有代码和注释，比如一个临时无害的 workround 类型的注释，会影响之后的 agent 的代码生成，滚雪球一样越来越多。  
  
虽然现在根本不怎么代码了，之前抽查，会发现记录代码修改历史记录的注释，TODO的注释，还有把代码用英文重复一遍的注释，而且其他 agent 发现以后，会毫不犹豫的加进去。  
  
所以大部分的注释应该删除，留下好注释，比如一些宏观层次的架构 公共 API/接口说明等等。  
  
OP 的 /no-comment 的这个 skill 做这个工作很不错，而且他还抽象出了他平时的工作流 skill，他自己的用来让 AI coding agent 的工作流，大家可以看看 [github.com/backnotprop/ps…](https://github.com/backnotprop/pstack)

![lauren](https://pbs.twimg.com/profile_images/2093473719830315008/oo09g1Ov_normal.jpg)

lauren@poteto

ban and delete most if not all code comments!  
  
agents love copying what already exists. a seemingly harmless comment explaining some temporary workaround is one of the worst viruses you can have in your codebase. like a weed it'll spread quickly as a tool for agents to quickly get their job done. before you know it, your codebase is overrun with hacks and stale comments. just one more workaround bro   
  
you can use pstack's /no-comments skill as a weedkiller. it'll seek out useless comments while keeping the ones that actually should exist (like explaining a browser quirk), and figure out how to solve them on a first principles basis  
  
here's a prompt you can try asking [@bot](https://x.com/bot):  
  
create a project agent that uses /poteto-mode to spawn a /swarm to use /no-comments and identify useless code comments we can prune in my repo. come back with a high level plan of which of these workarounds would be best solved by refactoring and which we can straight up delete  
  
[x.ai/bot/plugin/971…](https://x.ai/bot/plugin/9717366)

[🔗 View Quoted Tweet](https://x.com/poteto/status/2110149626133438732)

💬0🔄0❤️1👀252
