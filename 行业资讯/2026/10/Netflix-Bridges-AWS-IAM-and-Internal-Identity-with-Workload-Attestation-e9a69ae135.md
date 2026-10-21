---
title: "Netflix Bridges AWS IAM and Internal Identity with Workload Attestation"
source: "InfoQ"
category: "行业资讯"
score: 68
published: "2026-10-21T21:45:00+08:00"
link: "https://www.infoq.com/news/2026/10/netflix-workload-attestation-aws/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Netflix", "工作负载认证", "AWS IAM"]
---

# Netflix Bridges AWS IAM and Internal Identity with Workload Attestation

Netflix 为运行在 EMR 上的 Spark 任务设计工作负载认证机制，结合 AWS IAM 与控制面签名声明，签发短期 X.509 证书。

[阅读原文](https://www.infoq.com/news/2026/10/netflix-workload-attestation-aws/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://www.infoq.com/styles/static/images/logo/logo_bigger.jpg)

Netflix has developed a workload attestation mechanism for Apache Spark jobs running on Amazon EMR. The design combines AWS IAM identity with signed claims from Netflix’s control plane before issuing short-lived internal X.509 certificates, allowing managed compute workloads to authenticate to internal services without directly injecting credentials.

*By Leela Kumili*
