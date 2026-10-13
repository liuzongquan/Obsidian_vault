---
title: "Quoting Geoffrey Huntley"
source: "Simon Willison's Weblog"
category: "综合"
score: 78
published: "2026-10-13T21:32:00+08:00"
link: "https://simonwillison.net/2026/Oct/13/geoffrey-huntley/"
tags: ["Geoffrey Huntley", "编码智能体", "pre-commit钩子"]
---

# Quoting Geoffrey Huntley

Geoffrey Huntley分享：用pre-commit钩子检查git diff中绕过诊断库的直接调用并注入提示，强制编码智能体使用指定库，使表现稳定达标。

[阅读原文](https://simonwillison.net/2026/Oct/13/geoffrey-huntley/)

## 内容

> If the agent isn't using my diagnostics library, I could introspect and update AGENTS.md, but there's still a delta, and it'll drift. Instead, I write a pre-commit hook that checks the git diff for direct calls to observability modules that bypass my diagnostics module. Boom: fail the commit, inject a prompt telling the agent to use the diagnostics library. All of a sudden it's ten out of ten.

— [Geoffrey Huntley](https://ghuntley.com/agency/), nobody should type code by hand anymore. here's what's left.

Tags: [coding-agents](https://simonwillison.net/tags/coding-agents), [generative-ai](https://simonwillison.net/tags/generative-ai), [git](https://simonwillison.net/tags/git), [agentic-engineering](https://simonwillison.net/tags/agentic-engineering), [ai](https://simonwillison.net/tags/ai), [geoffrey-huntley](https://simonwillison.net/tags/geoffrey-huntley), [llms](https://simonwillison.net/tags/llms)
