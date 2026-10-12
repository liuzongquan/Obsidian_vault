---
title: "For the first design, we gave every dynamic block a ResizeObserver that wrote measured heights back ..."
source: "GitHub(@github)"
category: "技术工程"
score: 61
published: "2026-10-13T02:06:45+08:00"
link: "https://x.com/github/status/2109707360587612546"
tags: ["ResizeObserver", "布局回写", "性能开销"]
---

# For the first design, we gave every dynamic block a ResizeObserver that wrote measured heights back ...

GitHub首版用ResizeObserver回写高度会自触发，方案被弃用。

[阅读原文](https://x.com/github/status/2109707360587612546)

## 内容

For the first design, we gave every dynamic block a ResizeObserver that wrote measured heights back into the layout.  
  
We built it, then rejected it. An observer that writes a height back into the layout it’s watching can retrigger itself, and the cost grows with every mounted block.

💬1🔄0❤️1👀468📊1
