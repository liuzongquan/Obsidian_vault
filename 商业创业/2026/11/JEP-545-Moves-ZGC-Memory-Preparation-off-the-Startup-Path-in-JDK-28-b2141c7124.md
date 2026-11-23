---
title: "JEP 545 Moves ZGC Memory Preparation off the Startup Path in JDK 28"
source: "InfoQ"
category: "商业创业"
score: 68
published: "2026-11-23T23:30:00+08:00"
link: "https://www.infoq.com/news/2026/11/jep-545-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["ZGC", "JDK 28", "启动加速"]
---

# JEP 545 Moves ZGC Memory Preparation off the Startup Path in JDK 28

JEP 545 并入 JDK 28，把 ZGC 堆内存预触摸移到并发线程，启动提速约38%、预热90%，需开启 JEP 546 自适应堆参数。

[阅读原文](https://www.infoq.com/news/2026/11/jep-545-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/jep-545-jdk-28/en/headerimage/generatedHeaderImage-1795265408975.jpg)

JEP 545, Faster Startup and Warmup with ZGC, has been integrated into JDK 28, moving heap memory preparation onto concurrent worker threads. ZGC now pre-touches memory as it expands and upgrades small pages to large ones on Linux 6.1 and later, but the 2 MB initial heap behind the JEP's 38% startup and 90% warmup gains requires the adaptive heap sizing flag from JEP 546, which is off by default.

*By A N M Bazlur Rahman*
