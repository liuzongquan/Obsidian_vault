---
title: "Uber Cuts Translation Cache Memory by up to 90% While Keeping P99 Latency Below 1 MS"
source: "InfoQ"
category: "行业资讯"
score: 70
published: "2026-11-20T22:38:00+08:00"
link: "https://www.infoq.com/news/2026/11/uber-go-translation-cache/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Uber", "翻译缓存", "P99延迟"]
---

# Uber Cuts Translation Cache Memory by up to 90% While Keeping P99 Latency Below 1 MS

Uber 重构 Go 翻译缓存，初始内存降低 90% 以上，命中率超 99.9%，磁盘回源 p99 低于 100 微秒。

[阅读原文](https://www.infoq.com/news/2026/11/uber-go-translation-cache/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://www.infoq.com/styles/static/images/logo/logo_bigger.jpg)

Uber redesigned its Go-based translation cache to reduce its initial memory footprint by more than 90% while maintaining a cache hit rate above 99.9% and p99 disk-backed cache miss latency below 100 microseconds. The hybrid architecture combines in-memory keys and frequently accessed values with disk-backed storage, reducing garbage-collection overhead and memory consumption.

*By Leela Kumili*
