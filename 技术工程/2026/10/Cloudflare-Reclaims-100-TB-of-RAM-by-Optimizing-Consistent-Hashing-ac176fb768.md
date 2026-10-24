---
title: "Cloudflare Reclaims 100 TB of RAM by Optimizing Consistent Hashing"
source: "InfoQ"
category: "技术工程"
score: 72
published: "2026-10-24T16:10:00+08:00"
link: "https://www.infoq.com/news/2026/10/cloudflare-hashing-optimization/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Cloudflare", "一致性哈希", "节省100TB内存"]
---

# Cloudflare Reclaims 100 TB of RAM by Optimizing Consistent Hashing

Cloudflare 通过优化 pingora-ketama 中一致性哈希的 Rust 实现，将每个后端的哈希数量减少约 90%，为负载均衡服务省下超过 100 TB 内存。

[阅读原文](https://www.infoq.com/news/2026/10/cloudflare-hashing-optimization/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/cloudflare-hashing-optimization/en/headerimage/generatedHeaderImage-1790410589563.jpg)

Cloudflare recently documented how it reduced the memory footprint of its internal load-balancing service by more than 100 TB by optimizing the Rust implementation of consistent hashing in pingora-ketama. The changes compacted hash-ring entries and used statistical analysis of hash distribution and collision rates to reduce the number of hashes per backend by about 90%.

*By Renato Losio*
