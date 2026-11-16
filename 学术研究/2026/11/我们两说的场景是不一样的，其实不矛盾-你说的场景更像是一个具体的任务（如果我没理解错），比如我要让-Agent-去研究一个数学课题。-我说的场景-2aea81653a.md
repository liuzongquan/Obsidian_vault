---
title: "我们两说的场景是不一样的，其实不矛盾\n\n你说的场景更像是一个具体的任务（如果我没理解错），比如我要让 Agent 去研究一个数学课题。\n\n我说的场景是指 GrokBot 这种 Bot 类应用的主会话，..."
source: "宝玉(@dotey)"
category: "学术研究"
score: 65
published: "2026-11-17T03:33:49+08:00"
link: "https://x.com/dotey/status/2122412845656609046"
tags: ["GrokBot", "主会话调度", "模型分工"]
---

# 我们两说的场景是不一样的，其实不矛盾

你说的场景更像是一个具体的任务（如果我没理解错），比如我要让 Agent 去研究一个数学课题。

我说的场景是指 GrokBot 这种 Bot 类应用的主会话，...

宝玉解释 Bot 类应用主会话只做前台调度，复杂任务转发 Thread 由强模型执行的分层架构。

[阅读原文](https://x.com/dotey/status/2122412845656609046)

## 内容

我们两说的场景是不一样的，其实不矛盾  
  
你说的场景更像是一个具体的任务（如果我没理解错），比如我要让 Agent 去研究一个数学课题。  
  
我说的场景是指 GrokBot 这种 Bot 类应用的主会话，就是什么消息你都往一个会话发。  
  
但是实际执行任务的会新建 Thread，把消息转发给 Thread，让 Thread 去处理。  
  
对于这种具体任务，就应该按照你说的，让强的模型去调度，比如 Fable 去计划、调度和验收，Opus 去执行。  
  
回到你说的场景在 Grokbot 里面，我在数学研究Bot的主会话说要研究一个数学课题，主会话不会自己开始研究，而是新开一个 Thread，把我的要求都原样转发给 Thread，让 Thread 去做研究。  
  
这就好比主会话是前台（sonnet），它不需要多懂数学，当它识别到用户是要做一个负责数学任务，它开始一个新的任务（Thread），让数学专家（Fable）去处理，数学专家在执行任务的时候，又去找了几个研究生（Opus）去帮他做一些具体执行的任务。

![Green_Orange_GO](https://pbs.twimg.com/profile_images/1268936097033121792/HIFN57h6_normal.jpg)

Green\_Orange\_GO@gocggo

[@dotey](https://x.com/dotey) 我是用cc做research的，我很好奇官方以及宝玉老师为什么都推荐coordinator用简单一些的模型，thread用强一些的模型。对于我的课题来说数学性较强，我朴素的认为管理这个项目的主agent应该有更强的能力去统筹整个研究并参与决策，而subagent由主agent根据子任务的复杂度分配给不同强度的模型及effort。

[🔗 View Quoted Tweet](https://x.com/gocggo/status/2122173429604659307)

💬6🔄0❤️5👀1775📊5
