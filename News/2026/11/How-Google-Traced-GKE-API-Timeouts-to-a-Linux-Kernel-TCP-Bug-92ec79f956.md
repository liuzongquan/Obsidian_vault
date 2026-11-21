---
title: "How Google Traced GKE API Timeouts to a Linux Kernel TCP Bug"
source: "Infoq"
category: "News"
score: 65
published: "2026-11-21T17:44:00+08:00"
link: "https://www.infoq.com/news/2026/11/gke-kernel-network-bug/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["GKE", "Linux内核TCP", "API超时"]
---

# How Google Traced GKE API Timeouts to a Linux Kernel TCP Bug

Google 详解 GKE、Private Service Connect 与 Linux 内核三处缺陷叠加导致 API 间歇超时，影响约800名开发者部署。

[阅读原文](https://www.infoq.com/news/2026/11/gke-kernel-network-bug/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/gke-kernel-network-bug/en/headerimage/generatedHeaderImage-1794082671635.jpg)

Google recently detailed how three interacting bugs across Google Kubernetes Engine (GKE), Private Service Connect, and the Linux kernel caused intermittent Kubernetes API connectivity failures, blocking around 800 developers from deploying to production.

*By Renato Losio*
