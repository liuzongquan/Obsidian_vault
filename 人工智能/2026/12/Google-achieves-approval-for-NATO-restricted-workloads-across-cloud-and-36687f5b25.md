---
title: "Google achieves approval for NATO restricted workloads across cloud and AI services"
source: "Google Cloud Blog"
category: "人工智能"
score: 65
published: "2026-12-02T22:00:00+08:00"
link: "https://cloud.google.com/blog/topics/public-sector/google-achieves-approval-for-nato-restricted-workloads-across-cloud-and-ai-services/"
tags: ["NATO认证", "Google Cloud", "云安全"]
---

# Google achieves approval for NATO restricted workloads across cloud and AI services

Google Cloud获北约D32认证，可处理NATO受限工作负载。

[阅读原文](https://cloud.google.com/blog/topics/public-sector/google-achieves-approval-for-nato-restricted-workloads-across-cloud-and-ai-services/)

## 内容

At Google Cloud, we are committed to upholding the highest standards of security, compliance, and [digital sovereignty](http://goo.gle/sovereign-cloud) to foster trust across regulated customers including defense ministries, public sector institutions, and allied commands.

Google Cloud has achieved official security approval for NATO Restricted workloads under the NATO D32 framework. This approval was granted by Spain’s National Security Office (ONS) and the National Cryptologic Center (CCN) to support NATO Unclassified (NU) and NATO Restricted (NR) workloads for in-scope [Google Cloud services](https://docs.cloud.google.com/assured-workloads/docs/data-boundaries/nato) under the NATO Technical and Implementation Directive for the Protection of NATO Information within Public Cloud-Based Communication and Information Systems (Directive 32 or D32).

This milestone means that defense ministries and partners across NATO can leverage the scale and power of Google Cloud to modernize operations, improve logistics, and accelerate secure information sharing across member nations. Deploying workloads in a commercial cloud environment requires aligning with Directive 32, which specifies the baseline security requirements for public cloud services supporting NATO Unclassified (NU), NATO Restricted (NR) and Spain’s national equivalent, Difusión Limitada (DL) classification levels.

### From platform approval to mission-ready systems: Enforcing compliance in authorized geographic regions

Google Cloud is dedicated to streamlining how regulated entities and defense organizations govern, configure, and audit their workloads to satisfy strict regulatory requirements. To help defense organizations address these jurisdictional requirements, Google Cloud implements preventative guardrails via the NATO Data Boundary using Assured Workloads controls at the folder or project level. Organizations can enforce sovereignty and location guardrails across the following key domains for covered services:

1. **Data residency at rest:** Confine compute, storage, databases, and workloads to a designated national cloud region — such as Madrid for Spain, or other approved regions across NATO member nations — preventing the deployment or storage of in-scope resource data outside the authorized boundary.
2. **Data residency for ML processing:** Confine ML processing operations to only regions within NATO member countries via a designated cloud jurisdiction — such as the United States or European Union — preventing ML processing operations of in-scope data for select models outside the authorized boundary.
3. **Regionalized management and services endpoints:** Restrict Google Cloud services usage, and use a regionalized endpoint, so that day-to-day workload management remains anchored within the target region.
4. **In-country encryption key control:** Enforce in-region customer-managed encryption keys (CMEK) backed by regional cloud KMS/HSM clusters to keep cryptographic keys isolated within approved regions.
5. **Localized audit logging:** Restrict default and required Cloud Logging buckets to approved NATO regions and disable non-compliant logging features; customers can additionally enable Data Access audit logs and configure locked log buckets with custom multi-year retention policies to meet national audit requirements.
6. **NATO-aligned support routing:** Support access controls are set to personnel physically located within approved NATO jurisdictions, aligning support operations with national and alliance location requirements.
7. **Access transparency:** Record the actions that Google personnel take when accessing customer data. Access transparency log entries include details such as the affected resource and action, the time of the action, the reason for the action, and information about the accessor.

### Accelerating the Future of Collective Security

With this approval [NATO Data Boundary](https://docs.cloud.google.com/assured-workloads/docs/data-boundaries/nato) Google Cloud provides an open, modern, and sovereign digital foundation for NATO member states. Defense leaders can now securely adopt sovereign AI, multi-domain analytics, and collaborative operational systems backed by national and allied security accreditations.

To learn more about how Google Cloud supports defense and public sector compliance requirements, connect with your Google Cloud Public Sector representative or explore our [Data Boundary](https://cloud.google.com/assured-workloads) documentation.
