---
title: "Command hooks are great when a rule is mechanical. \"Is this command touching production data?\" is no..."
source: "Ado(@adocomplete)"
category: "综合"
score: 70
published: "2026-12-05T03:04:15+08:00"
link: "https://x.com/adocomplete/status/2128928384361394413"
tags: ["Claude Code", "PreToolUse", "Stop钩子"]
---

# Command hooks are great when a rule is mechanical. "Is this command touching production data?" is no...

开发者演示Claude Code提示钩子用法：PreToolUse拦截删改共享数据，Stop校验是否跑测试。

[阅读原文](https://x.com/adocomplete/status/2128928384361394413)

## 内容

Command hooks are great when a rule is mechanical. "Is this command touching production data?" is not. A prompt hook sends the hook input plus your sentence to a Claude model (the small background one by default) and gets back { ok, reason }.  
  
On PreToolUse, add continueOnBlock: true so the reason goes back to Claude as a tool error and it adjusts, instead of ending the turn. On Stop, ok: false makes the reason Claude's next instruction, so it keeps working.  
  
How I use it:  
- PreToolUse on Bash: "Block anything that deletes or rewrites shared data"  
- Stop: "Did Claude run the tests after its last edit?"

💬1🔄0❤️2👀346📊1
