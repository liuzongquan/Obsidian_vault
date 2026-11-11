---
title: "我最近的做法居然和 Matt 不谋而合，现在启动 agent 已经不是在各个项目 repo 中了，而是有一个叫做 start repo 的统一入口，里面存放了所有的 steering 文件，比如 ag..."
source: "Viking(@vikingmute)"
category: "综合"
score: 70
published: "2026-11-11T20:07:31+08:00"
link: "https://x.com/vikingmute/status/2120488589750579646"
tags: ["Home Repo", "AGENTS.md", "多仓库管理"]
---

# 我最近的做法居然和 Matt 不谋而合，现在启动 agent 已经不是在各个项目 repo 中了，而是有一个叫做 start repo 的统一入口，里面存放了所有的 steering 文件，比如 ag...

开发者分享用统一home repo集中管理agents.md、skills与steering文件，便于跨项目操作Agent。

[阅读原文](https://x.com/vikingmute/status/2120488589750579646)

## 内容

我最近的做法居然和 Matt 不谋而合，现在启动 agent 已经不是在各个项目 repo 中了，而是有一个叫做 start repo 的统一入口，里面存放了所有的 steering 文件，比如 agents.md skills design.md wiki 配置等等，不用重复在各 repo 中配置，然后通过一个简单的 md 文档告诉 agent 其他项目的路径，可以从那里直达。  
  
这样 Agent 就知道其他项目在哪 可以直接操作它们，同时所有的 skills、steering 文件、规则都集中在主仓库统一管理，这样统一入口，可以一次性统一调整一些全局的规则，假如几个项目有联系的话，agent 也可以很轻松的一块进行管理或者修改，很方便，效率更高。

![Matt Pocock](https://pbs.twimg.com/profile_images/1666460461884211204/SmBm505D_normal.jpg)

Matt Pocock@mattpocockuk

A lot of folks ask me "how do you work with agents in multiple repos at once?"  
  
I have a very simple solution - the Home Repo  
  
I have a single repo (the home) where all of my skills, steering files, wiki etc live.  
  
I run my agent in the home repo, and then inside AGENTS.md I have pointers to the other repos:  
  
```  
For skills, clone mattpocock/skills to ~/repos/skills.  
For Sandcastle, clone mattpocock/sandcastle to ~/repos/sandcastle  
```  
  
This is extremely simple and incredibly effective. The home repo lets you:  
  
1. Put all your steering files and tooling in one place  
2. Have a single spot to run all your agents in  
3. Make sweeping changes over multiple repos  
  
Talked about this in the course yesterday and folks are loving it (see below).  
  
I'm sure you will too. Enjoy!

![Tweet Image](https://pbs.twimg.com/media/HWyuBkPXwAAPOF3.png)

[🔗 View Quoted Tweet](https://x.com/mattpocockuk/status/2120260969750540327)

💬11🔄1❤️16👀956📊13
