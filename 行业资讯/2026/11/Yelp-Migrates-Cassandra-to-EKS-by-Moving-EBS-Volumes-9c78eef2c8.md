---
title: "Yelp Migrates Cassandra to EKS by Moving EBS Volumes"
source: "InfoQ"
category: "行业资讯"
score: 62
published: "2026-11-18T17:00:00+08:00"
link: "https://www.infoq.com/news/2026/11/kubernetes-cassandra-eks/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Yelp", "Cassandra", "EKS"]
---

# Yelp Migrates Cassandra to EKS by Moving EBS Volumes

Yelp通过将原有EBS卷重新指向新Pod，把Cassandra集群从自管Kubernetes迁移至Amazon EKS。

[阅读原文](https://www.infoq.com/news/2026/11/kubernetes-cassandra-eks/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/kubernetes-cassandra-eks/en/headerimage/generatedHeaderImage-1794921404342.jpg)

Yelp has moved its Cassandra fleet from legacy self-managed Kubernetes clusters to Amazon EKS by re-pointing existing EBS volumes at new pods, rather than streaming data between nodes.

*By Claudio Masolo*
