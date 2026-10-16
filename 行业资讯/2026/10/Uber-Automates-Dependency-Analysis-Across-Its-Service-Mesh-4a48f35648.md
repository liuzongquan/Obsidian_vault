---
title: "Uber Automates Dependency Analysis Across Its Service Mesh"
source: "InfoQ"
category: "行业资讯"
score: 68
published: "2026-10-16T22:39:00+08:00"
link: "https://www.infoq.com/news/2026/10/uber-automated-dependency/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Uber", "服务网格", "依赖分析"]
---

# Uber Automates Dependency Analysis Across Its Service Mesh

Uber 自研依赖分析系统，用 RPC 中间件与生产指标关联调用方与下游故障。

[阅读原文](https://www.infoq.com/news/2026/10/uber-automated-dependency/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/uber-automated-dependency/en/headerimage/generatedHeaderImage-1791060253143.jpg)

Uber has developed an automated dependency analysis system that uses RPC middleware and production metrics to correlate caller and downstream failures. The approach classifies dependencies as fail-close, fail-open, or unknown and addresses limitations of sampled distributed tracing for rare failures across Uber’s large service mesh.

*By Leela Kumili*
