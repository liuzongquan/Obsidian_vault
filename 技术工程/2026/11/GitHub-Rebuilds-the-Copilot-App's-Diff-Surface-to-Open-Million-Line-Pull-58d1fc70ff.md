---
title: "GitHub Rebuilds the Copilot App's Diff Surface to Open Million-Line Pull Requests Without Jank"
source: "InfoQ"
category: "技术工程"
score: 70
published: "2026-11-16T18:32:00+08:00"
link: "https://www.infoq.com/news/2026/11/github-pull-requests-rebuild/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Copilot", "Diff视图", "百万行PR"]
---

# GitHub Rebuilds the Copilot App's Diff Surface to Open Million-Line Pull Requests Without Jank

GitHub重构Copilot应用的差异视图，可流畅渲染2200个文件、超百万行的拉取请求。

[阅读原文](https://www.infoq.com/news/2026/11/github-pull-requests-rebuild/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/github-pull-requests-rebuild/en/headerimage/generatedHeaderImage-1794747791339.jpg)

GitHub engineers rebuilt the diff view in the Copilot app to handle a pull request with 2,200 files, over a million changed lines and 400 inline comments. The design separates fixed-height code rows from variable-height comment blocks, which are measured in batches near the viewport. Performance is checked through CI budgets and automated app runs.

*By Daniel Curtis*
