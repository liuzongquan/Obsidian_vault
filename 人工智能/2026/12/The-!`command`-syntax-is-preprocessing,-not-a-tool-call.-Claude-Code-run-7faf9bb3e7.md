---
title: "The !`command` syntax is preprocessing, not a tool call. Claude Code runs it, swaps the placeholder ..."
source: "Ado(@adocomplete)"
category: "人工智能"
score: 68
published: "2026-12-03T00:17:37+08:00"
link: "https://x.com/adocomplete/status/2128161675111199182"
tags: ["Claude Code", "SKILL.md", "预处理语法"]
---

# The !`command` syntax is preprocessing, not a tool call. Claude Code runs it, swaps the placeholder ...

开发者解释Claude Code中!`command`属预处理而非工具调用，以及fork产生独立子Agent的行为细节。

[阅读原文](https://x.com/adocomplete/status/2128161675111199182)

## 内容

The !`command` syntax is preprocessing, not a tool call. Claude Code runs it, swaps the placeholder for the output, and only then hands the skill to Claude. No "let me check the diff first" turn.  
  
context: fork starts a fresh subagent with the skill as its prompt, in the background by default. It does not see your chat, so the skill has to stand on its own. (Yes, the name says fork. It is not a fork of your conversation.)  
  
A failing command aborts the entire skill, so append || true to anything allowed to fail. (Exit 1 from grep, git diff and the like is forgiven.)

💬1🔄0❤️2👀212📊1
