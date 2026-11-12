---
title: "Simplifying last mile cloud connectivity with Lumen and partner Cross-Cloud Interconnect"
source: "Google Cloud Blog"
category: "综合"
score: 63
published: "2026-11-13T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/networking/partner-cross-cloud-interconnect-for-last-mile-delivered-by-lumen/"
tags: ["Cross-Cloud Interconnect", "Lumen", "最后一公里连接"]
---

# Simplifying last mile cloud connectivity with Lumen and partner Cross-Cloud Interconnect

Google Cloud 联合 Lumen 推出面向私有云与本地数据中心的 partner Cross-Cloud Interconnect 预览。

[阅读原文](https://cloud.google.com/blog/products/networking/partner-cross-cloud-interconnect-for-last-mile-delivered-by-lumen/)

## 内容

Cross-Cloud Interconnect is expanding to connect to more of your workloads. We designed Google Cloud's [Cross-Cloud Network](https://cloud.google.com/solutions/cross-cloud-network) to simplify and optimize how organizations connect and secure applications across cloud and on-premises environments. Last year, we [launched partner Cross-Cloud Interconnect for AWS](https://cloud.google.com/blog/products/networking/extending-cross-cloud-interconnect-to-aws-and-partners/) based on an open specification, turning complex cross-cloud network builds into a managed service that provisions in minutes. 

Today, we are extending **partner Cross-Cloud Interconnect for last mile**, starting in preview with Lumen Technologies, to bring that same simplicity and high-bandwidth connectivity to private clouds, on-premises data centers, neoclouds, and other clouds with expanded reach.

“The network needs to become as dynamic and easy to consume as the cloud itself. By bringing Google Cloud and Lumen connectivity together, we’re making it simpler for enterprises to connect their locations to the cloud with the performance and reliability they need. This is an important step toward a more programmable, cloud-like networking experience.” - Jim Fowler, EVP, Chief Technology & Product Officer, Lumen Technologies

Enterprise workloads and AI pipelines run across an increasing mix of public clouds, specialized neoclouds, private clouds, and on-premises sites. AI agents are also starting to assist with data and operational technology at customer branches, retail stores, and factory floors. Moving data reliably across these environments requires high-capacity private connectivity, but provisioning and managing that connectivity still relies on separate tools, providers, and operational models.

Cloud compute and storage capacity spin up in seconds, while connecting a physical site or private cloud can take weeks or months of manual quoting, cross-connect ordering, and routing configuration. Building solutions for high availability adds even more friction, as network engineers have to coordinate dual circuits across separate facilities, configure BGP failover, and manage encryption keys manually. With **partner Cross-Cloud Interconnect for last mile** and Lumen Technologies, you can leverage Lumen's expansive last-mile network to establish dedicated Layer 3 private connectivity to Google Cloud in minutes instead of months.

![image1](https://storage.googleapis.com/gweb-cloudblog-publish/images/image1_lRomlkZ.max-1000x1000.png)

### Programmable, resilient cloud connectivity

Partner Cross-Cloud Interconnect uses the open [interconnect API](https://github.com/aws/Interconnect) specifications and provisioning process, so network teams can use one operational runbook for private cloud, neocloud, on-premises, and multicloud connections. 

* **On-demand connectivity to any environment:** 1 to 50 Gbps scaling in minutes across public clouds, private clouds, AI neoclouds, and on-premises locations
* **Resilient and secure by default:** pre-provisioned capacity across redundant routers in separate facilities/EADs, coordinated maintenance, and wire-speed MACsec encryption
* **Lower total cost of ownership (TCO):** predictable flat-rate bandwidth tiers inclusive of Google Cloud data egress, eliminating idle physical port capacity and cross-connect fees

### Choose the option that fits your needs

[**Partner Cross-Cloud Interconnect for CSPs**](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/partner-cci-for-csp-overview)**:** best for flexible, automated multicloud connectivity

* Connect Google Cloud to providers like [AWS](https://docs.cloud.google.com/network-connectivity/docs/interconnect/how-to/cci/aws/connectivity-overview) or [OCI](https://docs.cloud.google.com/network-connectivity/docs/interconnect/how-to/cci/oci/connectivity-overview) without ordering dedicated physical ports or managing cross-connects

**Partner Cross-Cloud Interconnect for last mile:** best for expanding reach to private clouds, neoclouds, on-premises sites, and multicloud environments

* Leverage partner last-mile networks, starting with Lumen, to connect your private clouds, neoclouds, data centers, and other cloud locations without waiting on long provisioning lead times

### Availability

Partner Cross-Cloud Interconnect for last mile is available in preview in us-east4 (Northern Virginia) with Lumen Technologies, with additional regions coming soon. 

To join in the preview, [express your interest via this form](https://forms.gle/recCuFsEkZ3XRJ3h8), or contact your Google Cloud or Lumen account team. You can also read the [Lumen announcement](https://www.lumen.com/blog/en-us/lumen-cloud-interconnect-google-cloud-partner-interconnect) to learn more.
