---
title: "关注这种模式的，matt 新写了一篇长文可以看下：https://t.co/KnwDLt9DwB\n叫 home-repo-pattern，文章中提供了一长串的提示词同时可以配合 grill me，问答..."
source: "Viking(@vikingmute)"
category: "综合"
score: 68
published: "2026-11-12T20:21:38+08:00"
link: "https://x.com/vikingmute/status/2120854530447524231"
tags: ["home-repo-pattern", "Agent配置", "Matt"]
---

# 关注这种模式的，matt 新写了一篇长文可以看下：https://t.co/KnwDLt9DwB
叫 home-repo-pattern，文章中提供了一长串的提示词同时可以配合 grill me，问答...

推荐 Matt 新文 home-repo-pattern，介绍用统一入口仓库集中管理各项目的 Agent 配置文件。

[阅读原文](https://x.com/vikingmute/status/2120854530447524231)

## 内容

关注这种模式的，matt 新写了一篇长文可以看下：[aihero.dev/the-home-repo-…](https://www.aihero.dev/the-home-repo-pattern)  
叫 home-repo-pattern，文章中提供了一长串的提示词同时可以配合 grill me，问答以后可以根据自身的情况进行接入和改进。

![Tweet Image](https://pbs.twimg.com/media/HW7J1qMbMAA3y_7.jpg)

![Viking](https://pbs.twimg.com/profile_images/725179208528322560/TPjU7qop_normal.jpg)

Viking@vikingmute

我最近的做法居然和 Matt 不谋而合，现在启动 agent 已经不是在各个项目 repo 中了，而是有一个叫做 start repo 的统一入口，里面存放了所有的 steering 文件，比如 agents.md skills design.md wiki 配置等等，不用重复在各 repo 中配置，然后通过一个简单的 md 文档告诉 agent 其他项目的路径，可以从那里直达。  
  
这样 Agent 就知道其他项目在哪 可以直接操作它们，同时所有的 skills、steering 文件、规则都集中在主仓库统一管理，这样统一入口，可以一次性统一调整一些全局的规则，假如几个项目有联系的话，agent 也可以很轻松的一块进行管理或者修改，很方便，效率更高。

[🔗 View Quoted Tweet](https://x.com/vikingmute/status/2120488589750579646)

💬3🔄1❤️14👀1015📊6
