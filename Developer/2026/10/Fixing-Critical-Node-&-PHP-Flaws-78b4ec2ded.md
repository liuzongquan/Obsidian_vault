---
title: "Fixing Critical Node & PHP Flaws"
source: "Windsurf Blog"
category: "Developer"
score: 74
published: "2026-10-22T08:00:00+08:00"
link: "https://devin.ai/blog/vulnerability-fixes-plugin"
tags: ["Devin", "Vulnerability Fixes", "代码修复"]
---

# Fixing Critical Node & PHP Flaws

Devin团队开源Vulnerability Fixes插件，可自动定位受影响仓库、修复并测试PHP与Node.js漏洞。

[阅读原文](https://devin.ai/blog/vulnerability-fixes-plugin)

## 内容

On October 21, 2026 the PHP and Node.js projects released security updates addressing vulnerabilities that can allow remote code execution. We packaged the remediation workflow we used ourselves into Vulnerability Fixes, an open-source plugin for Devin and any coding agent: it identifies affected repositories, asks before changing anything, patches each deployment to a verified fixed version, tests before and after, and opens one focused PR per repo.
