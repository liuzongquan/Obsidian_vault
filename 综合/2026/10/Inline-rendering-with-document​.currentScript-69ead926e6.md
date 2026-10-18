---
title: "Inline rendering with document​.currentScript"
source: "Simon Willison's Weblog"
category: "综合"
score: 66
published: "2026-10-18T05:11:12+08:00"
link: "https://simonwillison.net/2026/Oct/17/document-currentscript/"
tags: ["document.currentScript", "内联渲染", "JavaScript技巧"]
---

# Inline rendering with document​.currentScript

Lean Rada 分享利用 document.currentScript 在页面加载时用内联脚本替换自身，实现极简内联模板渲染。

[阅读原文](https://simonwillison.net/2026/Oct/17/document-currentscript/)

## 内容

**[Inline rendering with document​.currentScript](https://leanrada.com/notes/inline-rendering-currentscript/)**

Lean Rada describes a neat trick that takes advantage of the [document.currentScript](https://developer.mozilla.org/en-US/docs/Web/API/Document/currentScript) property. You can use that to drop in a tiny inline `<script>` element that replaces itself when the page loads:

```
The year is <script>
document.currentScript.replaceWith(
  new Date().getFullYear())</script>
```

If you define a shortcut function like this:

```
$=(...n)=>document.currentScript.replaceWith(...n)
```

You get a tiny template language:

```
The year is <script>$(new Date().getFullYear())</script>
```

Tags: [javascript](https://simonwillison.net/tags/javascript)
