---
title: "Pinterest Uses Event Time Watermarks to Finalize Petabyte Scale Data Partitions"
source: "InfoQ"
category: "行业资讯"
score: 64
published: "2026-10-19T22:37:00+08:00"
link: "https://www.infoq.com/news/2026/10/pinterest-event-time-partition/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Pinterest", "Apache Flink", "Iceberg水位线"]
---

# Pinterest Uses Event Time Watermarks to Finalize Petabyte Scale Data Partitions

Pinterest 基于 Flink 事件时间与 Iceberg 元数据发布不回退水位线，实现 PB 级 CDC 数据分区终结判定。

[阅读原文](https://www.infoq.com/news/2026/10/pinterest-event-time-partition/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/pinterest-event-time-partition/en/headerimage/generatedHeaderImage-1791063877867.jpg)

Pinterest has introduced event time-based partition finalization for its database ingestion framework. The mechanism uses Apache Flink to track event time and Apache Iceberg metadata to publish a non-regressing watermark, helping downstream jobs determine when continuously ingested CDC data is sufficiently complete for processing.

*By Leela Kumili*
