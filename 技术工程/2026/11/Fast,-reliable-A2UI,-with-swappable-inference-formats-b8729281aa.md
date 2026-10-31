---
title: "Fast, reliable A2UI, with swappable inference formats"
source: "Google Developers Blog"
category: "技术工程"
score: 76
published: ""
link: "https://developers.googleblog.com/fast-reliable-a2ui/"
tags: ["A2UI Express", "Token省3倍", "生成式UI"]
---

# Fast, reliable A2UI, with swappable inference formats

Google 为 A2UI 增加可切换推理格式，A2UI Express 最多省 3 倍 token 并将延迟降低。

[阅读原文](https://developers.googleblog.com/fast-reliable-a2ui/)

## 内容

A2UI now supports swappable inference formats, introducing A2UI Express which uses up to 3x fewer tokens and cuts latency by compiling compact Python-style syntax into standard A2UI JSON via Agent SDKs. Developers can also use controlled generation with TypeSafe's Jev system-decision models to render known-shape screens in under 300 ms while smaller models stream text. These updates require no changes to frontend renderers or component catalogs, offering flexible performance levers for generative UI development across Python, TypeScript, and Dart.
