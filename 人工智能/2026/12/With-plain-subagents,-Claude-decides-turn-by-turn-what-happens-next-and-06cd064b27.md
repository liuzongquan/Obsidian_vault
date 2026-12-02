---
title: "With plain subagents, Claude decides turn by turn what happens next and every result lands in its co..."
source: "Ado(@adocomplete)"
category: "人工智能"
score: 75
published: "2026-12-02T00:17:17+08:00"
link: "https://x.com/adocomplete/status/2127799205443887415"
tags: ["Claude Code", "agent()", "并行"]
---

# With plain subagents, Claude decides turn by turn what happens next and every result lands in its co...

介绍动态工作流用agent()/pipeline()/parallel()后台运行最多16个Agent。

[阅读原文](https://x.com/adocomplete/status/2127799205443887415)

## 内容

With plain subagents, Claude decides turn by turn what happens next and every result lands in its context.   
  
A dynamic workflow moves that plan into a script: agent(), pipeline() and parallel(), runs in the background, up to 16 agents at once by default.  
  
How I use it:  
  
- use a workflow to audit every route under src/routes/ for missing auth and permission gaps  
- use a workflow to find flaky tests, stop after two quiet rounds  
- /deep-research when I want claims cross-checked, not just collected  
  
Also, using "ultracode" in your prompt will also create a dynamic workflow for that prompt.

💬2🔄0❤️23👀2329📊7
