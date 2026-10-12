---
title: "What we shipped is a recurring measurement pass, gated on idle and scoped to roughly 2400px around t..."
source: "GitHub(@github)"
category: "技术工程"
score: 61
published: "2026-10-13T02:06:46+08:00"
link: "https://x.com/github/status/2109707362110198016"
tags: ["GitHub Copilot", "高度测量", "空闲触发"]
---

# What we shipped is a recurring measurement pass, gated on idle and scoped to roughly 2400px around t...

GitHub采用空闲触发、视口约2400px范围的循环测量处理动态块高度。

[阅读原文](https://x.com/github/status/2109707362110198016)

## 内容

What we shipped is a recurring measurement pass, gated on idle and scoped to roughly 2400px around the viewport. Mounted blocks are ground truth. Observers normally only flag a block for the pass. They don’t write heights themselves.  
  
There’s one exception: a visible block resizing because of the user’s action can apply one synchronous correction before paint. That keeps the comment and code below it moving together without reopening the feedback loop.

💬1🔄0❤️0👀90📊1
