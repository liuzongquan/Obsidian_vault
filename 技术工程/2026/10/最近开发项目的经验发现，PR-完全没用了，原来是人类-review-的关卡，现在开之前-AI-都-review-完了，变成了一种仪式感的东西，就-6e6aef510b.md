---
title: "最近开发项目的经验发现，PR 完全没用了，原来是人类 review 的关卡，现在开之前 AI 都 review 完了，变成了一种仪式感的东西，就是看看 CI 变绿就无脑点通过了。\n\n现在我的开发方式变..."
source: "Viking(@vikingmute)"
category: "技术工程"
score: 72
published: "2026-10-16T15:56:11+08:00"
link: "https://x.com/vikingmute/status/2111003256646504772"
tags: ["AI Code Review", "多Agent", "worktree"]
---

# 最近开发项目的经验发现，PR 完全没用了，原来是人类 review 的关卡，现在开之前 AI 都 review 完了，变成了一种仪式感的东西，就是看看 CI 变绿就无脑点通过了。

现在我的开发方式变...

开发者分享用多 Agent 交叉 review 替代人工 PR 审核并全自动合并的流程。

[阅读原文](https://x.com/vikingmute/status/2111003256646504772)

## 内容

最近开发项目的经验发现，PR 完全没用了，原来是人类 review 的关卡，现在开之前 AI 都 review 完了，变成了一种仪式感的东西，就是看看 CI 变绿就无脑点通过了。  
  
现在我的开发方式变成了，同一项目多个 feature，采用基于 worktree 的多 branch 并行开发，开发完了，大 feature，双甚至三 Agent 用不同模型从头开始交叉 review ，改 P0 - P1 的共性问题，别的不管了，小修改，直接一个模型 review 一次。  
  
Review 通过以后，跑一次全量 E2E，跑 pre-commit 检查，没问题就直接 merge main 提交了，整个流程可以完全自动化，不用任何人工确认了。

💬1🔄0❤️3👀556📊2
