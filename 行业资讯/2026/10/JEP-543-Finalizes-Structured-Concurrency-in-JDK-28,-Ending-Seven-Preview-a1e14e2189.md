---
title: "JEP 543 Finalizes Structured Concurrency in JDK 28, Ending Seven Preview Rounds"
source: "InfoQ"
category: "行业资讯"
score: 62
published: "2026-10-19T22:30:00+08:00"
link: "https://www.infoq.com/news/2026/10/jep-543-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["JDK 28", "结构化并发", "JEP 543"]
---

# JEP 543 Finalizes Structured Concurrency in JDK 28, Ending Seven Preview Rounds

JDK 28 通过 JEP 543 正式定稿结构化并发，API 与 JDK 27 一致，移除 --enable-preview 即可使用。

[阅读原文](https://www.infoq.com/news/2026/10/jep-543-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/jep-543-jdk-28/en/headerimage/generatedHeaderImage-1792296304479.jpg)

JDK 28 finalizes structured concurrency through JEP 543, with no API changes from JDK 27. Teams on JDK 27 only need to drop --enable-preview and recompile. Code written for JDK 25 or 26 must adapt to the R\_X exception type parameter, ExecutionException wrapping, and the abstract timeout() joiner callback.

*By A N M Bazlur Rahman*
