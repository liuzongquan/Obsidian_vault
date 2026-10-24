---
title: "Windsurf Next 3.11.1216"
source: "Windsurf Next Changelog"
category: "Developer"
score: 70
published: "2026-10-24T08:00:00+08:00"
link: "https://docs.devin.ai/desktop/changelog-next#v3-11-1216"
tags: ["Windsurf Next", "Devin CLI", "修复终端"]
---

# Windsurf Next 3.11.1216

Windsurf Next 3.11.1216修复Devin本地会话权限及终端内嵌图片崩溃问题。

[阅读原文](https://docs.devin.ai/desktop/changelog-next#v3-11-1216)

## 内容

**Fixed**

* Members whose org role has no Devin Cloud session permissions can see, open and start Devin Local sessions again.
* On Windows, `devin` is available in a new terminal (PowerShell, Command Prompt, Windows Terminal and Git Bash) right after **Install Devin CLI**, without signing out first. On macOS and Linux, running **Install Devin CLI** again refreshes the link instead of failing.
* A saved sign-in keeps working after updating on machines where the editor’s own connections to the Devin servers fail.
* Devin Local sessions no longer crash when a terminal command prints an inline image (sixel, iTerm2 or kitty).

Download 3.11.1216
