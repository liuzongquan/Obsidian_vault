---
title: "One bug that held us back was “don’t correct while you’re scrolling.” It was a timestamp guard, and ..."
source: "GitHub(@github)"
category: "技术工程"
score: 60
published: "2026-10-13T02:06:46+08:00"
link: "https://x.com/github/status/2109707363976675751"
tags: ["GitHub Copilot", "时间戳守卫", "缺陷修复"]
---

# One bug that held us back was “don’t correct while you’re scrolling.” It was a timestamp guard, and ...

GitHub描述滚动时误触发时间戳守卫致阅读位置漂移的缺陷成因。

[阅读原文](https://x.com/github/status/2109707363976675751)

## 内容

One bug that held us back was “don’t correct while you’re scrolling.” It was a timestamp guard, and our own programmatic scrolls refreshed it.  
  
Toggle the sidebar, and the diff pane changes width. Wrapped lines reflow, and the surface emits a small scroll as it settles. The guard read that as your input and skipped the correction meant to keep your place. The file you were reading drifted off screen.

💬1🔄0❤️0👀94📊1
