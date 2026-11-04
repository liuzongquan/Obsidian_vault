---
title: "Fast, reliable A2UI, with swappable inference formats"
source: "Google Developers Blog"
category: "技术工程"
score: 76
published: ""
link: "https://developers.googleblog.com/fast-reliable-a2ui/"
tags: ["A2UI Express", "Token省3倍", "延迟降低"]
---

# Fast, reliable A2UI, with swappable inference formats

A2UI新增可换推理格式，A2UI Express显著减少Token并降低延迟，前端渲染无需改动。

[阅读原文](https://developers.googleblog.com/fast-reliable-a2ui/)

## 内容

A2UI now supports swappable inference formats, introducing A2UI Express which uses up to 3x fewer tokens and cuts latency by compiling compact Python-style syntax into standard A2UI JSON via Agent SDKs. Developers can also use controlled generation with TypeSafe's Jev system-decision models to render known-shape screens in under 300 ms while smaller models stream text. These updates require no changes to frontend renderers or component catalogs, offering flexible performance levers for generative UI development across Python, TypeScript, and Dart.
