---
title: "Built for enterprise reliability: Inside Google's self-healing global network for the AI era"
source: "Google Cloud Blog"
category: "人工智能"
score: 68
published: "2026-12-03T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/networking/inside-googles-self-healing-global-network-for-the-ai-era/"
tags: ["自愈网络", "Google骨干网", "容量规划"]
---

# Built for enterprise reliability: Inside Google's self-healing global network for the AI era

Google Cloud解析其全球骨干网如何通过提前容量规划与秒级故障绕行实现自愈。

[阅读原文](https://cloud.google.com/blog/products/networking/inside-googles-self-healing-global-network-for-the-ai-era/)

## 内容

At Google, we like to describe our network backbone as self-healing: In the event of an outage or performance degradation, there are several layers of the network stack that all contribute to righting the ship. But for enterprise architects migrating mission-critical workloads, the cloud provider's network can sometimes feel like a "black box." When planning complex failover designs or evaluating how the infrastructure handles industry outages, the question is always: How does Google's built-in reliability actually operate under the hood? Whether you’re a network architect designing failover mechanisms for a distributed application, or are evaluating whether the Google Cloud network can support your mission-critical and AI workloads, it’s good to understand the various techniques and technologies that we use to make our network backbone reliable and self-healing. 

As a global-scale cloud infrastructure provider, Google Cloud achieves a resilient, self-healing network with a combination of proactive capacity planning, detect and route around any network failures within a few seconds, and decoupled control and data planes, across several layers. Read on to learn how these intelligent systems and architectural principles mitigate common failure modes in our quest to provide enterprise-grade performance and predictability.

### **The foundation: Proactive planning and SRE**

Network resiliency starts long before you send a single packet. Google’s global backbone is built on multiple independent fiber paths, with continuous monitoring and capacity forecasted five years, three years and three to six months in advance. Such capacity planning years in advance allows Google to build new capacity/connectivity roll outs while adding additional capacity based on usage increases in a few months. Meanwhile, engineering teams continuously run complex "what-if" scenarios, to verify the network can absorb sudden shifts in traffic without user impact.

This planning is operationalized through strict best practices developed by the Site Reliability Engineering (SRE) team. For instance, software and configuration updates are deployed through progressive, staged rollouts across isolated failure domains, with automated health checks that halt or roll back changes if anomalies are detected. Similarly, during planned maintenance, we follow a "drain and verify" protocol, where traffic is proactively migrated from targeted links, verifying that surviving paths have ample capacity before work begins. Together, these practices allow routine changes and maintenance to happen without noticeable impact to the user.

### **Structural integrity: Plane isolation**

A core architectural principle for enterprise-grade resiliency is strict logical separation between the management, control, and data planes. A decoupled design ensures that a failure in one functional area does not cascade into another.

* **Management plane**: API layer where intent is defined. A disruption here only prevents new configuration changes; it does not impact existing traffic flow.
* **Control plane**: A regionally distributed software-defined network (SDN) "brain" that translates intent into network instructions. Its resilient design allows a localized zone failure to be absorbed without impacting regional network logic.
* **Data plane**: The distributed "muscle" that handles packet forwarding. It functions autonomously and enters a "fail-static" mode during upper-layer disruptions, to keep traffic moving safely.

This means that if a higher-level plane (like the management or control plane) experiences an issue, the planes below it continue to operate based on the last known good configuration, and existing traffic flows are preserved. This helps prevent a control plane issue from bringing down your entire network.

### **Rapid recovery: Protective ReRoute**

After a sudden physical disruption like a fiber cut, traditional routing protocols often suffer from slow convergence times, as routers attempt to negotiate and agree on alternative paths to forward traffic. 

To help, we rely on [Protective ReRoute](https://cloud.google.com/blog/products/networking/how-protective-reroute-improves-network-resilience), a host-based technique developed by Google to detect a failure and intelligently re-steer traffic to a healthy, parallel path. Instead of waiting for a global network update, this technology capitalizes on the rich path diversity built into our network. By shifting traffic at the host level, it reduces network downtime caused by slow convergence and convergence failures by up to 84%, and mitigates the impact of physical failures long before higher-level routing software is aware of a problem.

![b1](https://storage.googleapis.com/gweb-cloudblog-publish/images/b1.max-1000x1000.jpg)

### **Intelligent traffic management: Bandwidth Enforcer**

Managing traffic surges during a failure requires more than just capacity; it requires that the entire system be globally aware. [Bandwidth Enforcer](https://research.google/pubs/bwe-flexible-hierarchical-bandwidth-allocation-for-wan-distributed-computing-2/) is a Google-designed policy-based traffic management system that governs all inter-fabric and WAN traffic on our global backbone. Bandwidth Enforcer consumes real-time network telemetry to allocate bandwidth directly at the source host — before traffic ever enters the shared WAN. It provides robust isolation and prevents network congestion by combining proactive, large-scale capacity planning with real-time, dynamic traffic shaping. 

### **Beyond 9s: Multi-shard and region isolation**

Traditionally, network reliability is discussed in terms of uptime percentages — three, four, or five nines, as it were. But in the AI era, long-tail events, blast radius, and deterministic performance are just as important. To further minimize the impact of an outage, Google employs network sharding and regionalization. By sharding our network infrastructure, we de-correlate outages and help prevent the spread of failures — such as malicious traffic or software bugs — from spreading across regions. This helps ensure that even in extreme scenarios, the blast radius of a failure is strictly contained. Each network shard has its own control, data, and management plane with de-correlated operations, providing both vertical and horizontal capacity scaling.

![b2](https://storage.googleapis.com/gweb-cloudblog-publish/images/b2.max-1000x1000.jpg)

Meanwhile, region isolation also minimizes impact and limits the blast radius of an outage or failure, effectively providing the resilience of multiple ISP networks — but without the complexity. For resilience, we integrate commercial routers from four manufacturers with our homegrown systems using open-source APIs (like OpenConfig); this provides silicon diversity and prevents a single software bug from compromising the whole network via sharding. This multi-shard network technology provides both vertical and horizontal capacity scaling, enabling our global WAN to support 10x traffic growth from 2020 to 2025. Combined with Protective ReRoute, these isolations deliver beyond-9s network reliability for mission-critical workloads by minimizing both the blast radius and duration of outages.

### **A closer look: Addressing few common network failures**

Every global network experiences failures. Here is how the Google Cloud network self-heals from these inevitable challenges and how you can track their impact using Google Cloud observability tools.

**Scenario 1: Fiber cut**A physical disruption to a subsea or terrestrial cable usually leads to packet loss. However, by using host-level monitoring with [Protective ReRoute](https://cloud.google.com/blog/products/networking/how-protective-reroute-improves-network-resilience), we bypass the failed path in milliseconds. And because our backbone is built on diverse fiber paths, a single cut is unlikely to isolate a region. For you, this means most fiber cuts are invisible. You can monitor the [Performance Dashboard](https://docs.cloud.google.com/network-intelligence-center/docs/performance-dashboard/concepts/overview) in Network Intelligence Center for sudden spikes in inter-region latency, but no immediate action is usually required.

**Scenario 2: Traffic surges on a shared network**Sudden traffic spikes — whether from a bursty AI workload or another tenant on the network — can risk saturating shared links. To prevent these kinds of noisy neighbors from impacting other customers, we combine ample backbone capacity with hierarchical bandwidth enforcement right at the source VM host, shaping excess traffic before it ever enters the shared network. This keeps core backbone latency consistent even during peak demand. If your own application experiences a sudden traffic surge and sees higher latency, you can use the [Performance Dashboard](https://docs.cloud.google.com/network-intelligence-center/docs/performance-dashboard/concepts/overview) and [Cloud Monitoring](https://cloud.google.com/monitoring) to quickly verify whether your workload is hitting project-specific bandwidth limits rather than a shared Google Cloud network issue.

**Scenario 3: The host-level bottleneck**A performance bottleneck can sometimes occur at a VM host's network interface. We use network virtualization to isolate tenants and guarantee performance by setting strict per-VM bandwidth limits on high-capacity physical host interfaces. You can check for "VM instance network bytes sent/received" metrics in Cloud Monitoring. If you hit these limits, you can upsize to a machine type with higher network bandwidth or scale out the workload across more VM instances.

**Scenario 4: The POP or metro failure**

For hybrid/cross cloud workloads connecting into Google Cloud via direct or private connectivity, multiple simultaneous link, path, facility power or cooling failures within a point of presence (POP) or metro can occasionally occur. Because of Google's highly redundant edge architecture, it takes several simultaneous, diverse failures before traffic is forced to reroute via the customer configured high availability POP connection in next-closest metro. When this happens, connectivity is automatically maintained, though you might observe a temporary increase in round-trip latency due to the geographical detour, but no manual intervention is required as the network continues to route traffic safely.

**Scenario 5: Interconnect link or attachment failures**

Private and dedicated enterprise connectivity between a customer's on-premises or another cloud provider’s data center and Google can be impacted by local fiber cuts, colocation device failures, or routine maintenance events. We recommend mitigating these localized disruptions by utilizing equal-cost multi-path (ECMP) routing and designing for 99.9% or 99.99% Cloud Interconnect availability — specifically deploying redundant connections across separate metro-edge availability domains (EADs) with ample spare capacity for failover. To further safeguard your critical application traffic over private connectivity between an on-prem data center or another cloud provider and Google, consider implementing [application awareness on Cloud Interconnect](https://cloud.google.com/blog/products/networking/cross-cloud-network-enhancements-for-distributed-workloads/?e=48754805), which can help support business continuity during potential network congestion events. 

### **The whole package**

At Google Cloud, the reliability of our network is the result of many years of deep research and systemic engineering. By integrating proactive SRE best practices, millisecond rerouting, intelligent bandwidth enforcement, and strict architectural isolation, we help ensure your mission-critical traffic continues to flow predictably across our global infrastructure.

To learn more, check out the following resources:

* Blog post: [Google's AI-powered next-generation global network: Built for the Gemini era](https://cloud.google.com/blog/products/networking/google-global-network-principles-and-innovations?e=48754805)
* Blog post: [Building scalable, resilient enterprise networks with Network Connectivity Center](https://cloud.google.com/blog/products/networking/resiliency-with-network-connectivity-center?e=48754805)
* Practitioner guide: [Use Protective ReRoute to optimize TCP network resiliency](https://docs.cloud.google.com/compute/docs/networking/tcp-optimization-for-network-resiliency)
* Architecture deep dive: [Google Cloud Networking under the hood: How Protective ReRoute increases resilience](https://cloud.google.com/blog/products/networking/how-protective-reroute-improves-network-resilience?e=48754805)
* Research paper: [BwE: Flexible, Hierarchical Bandwidth Allocation for WAN Distributed Computing](https://research.google.com/pubs/archive/43838.pdf)
* Tutorial: [Cloud Interconnect high availability (HA) topologies](https://docs.cloud.google.com/network-connectivity/docs/interconnect/tutorials/production-level-overview)
* Product documentation: [Performance Dashboard](https://cloud.google.com/network-intelligence-center/docs/performance-dashboard/concepts/overview)
