---
title: "AWS PrivateLink Tunnel Endpoints Open a Whole CIDR Range to Another Account"
source: "InfoQ"
category: "行业资讯"
score: 66
published: "2026-11-18T17:29:00+08:00"
link: "https://www.infoq.com/news/2026/11/aws-privatelink-tunnel-endpoints/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["AWS PrivateLink", "GENEVE", "VPC"]
---

# AWS PrivateLink Tunnel Endpoints Open a Whole CIDR Range to Another Account

AWS推出PrivateLink隧道端点，让消费方VPC通过GENEVE封装访问另一账户整段网络，仅支持TCP与DNS。

[阅读原文](https://www.infoq.com/news/2026/11/aws-privatelink-tunnel-endpoints/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/aws-privatelink-tunnel-endpoints/en/headerimage/generatedHeaderImage-1794476042263.jpg)

AWS has detailed tunnel endpoints, a PrivateLink endpoint type that gives a consumer VPC access to an entire network segment in another account rather than one resource at a time, over an overlapping address space and with consumer-initiated connections only. The consumer must wrap traffic in GENEVE; only TCP and DNS pass, and access logs cannot attribute traffic to a workload behind the endpoint.

*By Steef-Jan Wiggers*
