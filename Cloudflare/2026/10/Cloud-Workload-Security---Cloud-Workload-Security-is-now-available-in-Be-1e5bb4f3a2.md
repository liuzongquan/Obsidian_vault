---
title: "Cloud Workload Security - Cloud Workload Security is now available in Beta"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 66
published: "2026-10-19T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-19-cloud-workload-security-beta/"
tags: ["Cloudflare", "CWS", "Beta"]
---

# Cloud Workload Security - Cloud Workload Security is now available in Beta

Cloudflare 云工作负载安全（CWS）进入 Beta，可在请求到达云厂商前用 Rego 策略拦截。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-19-cloud-workload-security-beta/)

## 内容

[Cloud Workload Security (CWS)](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/) is now available in Beta. Apply policy controls to cloud API requests before they reach your cloud provider.

Define policies with request filters and Rego checks. For example, block requests that would make an R2 bucket public. Use workloads and policy sets to target your cloud environments.

Manage your policies in the Cloudflare dashboard. Run the CWS proxy in your environment and route client requests through it to enforce your policies.

CWS requires a Zero Trust subscription. The Zero Trust Free plan is sufficient.

To configure your first guardrail, follow [Get started with Cloud Workload Security](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/get-started/).
