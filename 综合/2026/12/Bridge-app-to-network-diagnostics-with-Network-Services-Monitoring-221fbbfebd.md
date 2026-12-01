---
title: "Bridge app-to-network diagnostics with Network Services Monitoring"
source: "Google Cloud Blog"
category: "综合"
score: 70
published: "2026-12-02T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/networking/network-services-monitoring-gke-network-diagnostics/"
tags: ["GKE", "网络服务监控", "L4遥测"]
---

# Bridge app-to-network diagnostics with Network Services Monitoring

Google Cloud 发布 Network Services Monitoring 预览版，为 GKE 提供带应用上下文的 L4 网络诊断视图。

[阅读原文](https://cloud.google.com/blog/products/networking/network-services-monitoring-gke-network-diagnostics/)

## 内容

When a Google Kubernetes Engine (GKE) service drops connections or hits timeouts, triage often bounces between application owners and network admins. 

And as workloads evolve from static microservices to sidecarless service meshes and AI agents, correlating application signals with the underlying network only gets more important.

We’re announcing the **preview** of[**Network Services Monitoring**](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/overview), which was first announced at Google Cloud Next ‘26.  Built for GKE [ambient networking](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ambient-overview), Network Services Monitoring visualizes layer 4 telemetry with application context generated directly from the data plane, so service owners and network teams can troubleshoot from the same view.

With Network Services Monitoring, you can visualize one-hop service dependencies with [App Hub](https://cloud.google.com/app-hub/docs/overview) context, triage performance issues, and correlate network flows with the services that generate them, all in just a few clicks. 

And because it uses the same application context as App Hub, service owners, network admins, platform operators, and SREs can work from a shared view when monitoring performance, reliability, and cost.

![1 - NSM Active Services and Dependency Map Walkthrough](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/1_-_NSM_Active_Services_and_Dependency_Map_Walkthrough.gif)

### **Key benefits**

* **Built-in L4 signals**: Get [network metrics](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/metrics-reference) (throughput, latency, connection counts, and error rates) aligned to current OpenTelemetry semantic conventions — without installing agents, changing code, or adding SDKs.
* **Predefined alerts**:  Set up recommended, network monitoring alerts in a few clicks.
* **One-hop dependency map**: Visualize upstream and downstream dependencies, identify top talkers, and isolate error bursts across your microservices.
* **Application diagnostics**: Open the [application monitoring](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring) dashboard for that service to troubleshoot application logic
* **Drill down into flows:** View detailed [VPC Flow Log](https://cloud.google.com/vpc/docs/about-flow-logs-records#record_format)s data for a specific service flow.

![3 - NSM VPC Flow Logs Drilldown (Key Benefits)](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/3_-_NSM_VPC_Flow_Logs_Drilldown_Key_Benefits.gif)

Drill-down into flows in Flow Analyzer, and run Connectivity Tests in-context

![2 - NSM Alert Policy Templates](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_-_NSM_Alert_Policy_Templates_QgWawod.max-1000x1000.png)

Drill-down into flows in Flow Analyzer, and run Connectivity Tests in-context

### **How to use Network Services Monitoring**

Network Services Monitoring simplifies two primary tasks for network operators.  

#### 1. Discovering services and map dependencies

Once you enable ambient networking and metrics on a GKE namespace, Network Services Monitoring lists active services under **active discovered resources** and registered [App Hub](https://cloud.google.com/app-hub/docs/overview) services without active traffic under **inactive discovered resources**. Select any active service to open its one-hop dependency map with App Hub application, service, and workload context.

Toggle **traffic** and **errors** edge overlays to spot top talkers, review inbound and outbound connections, and open **dashboard** time-series charts. 

In addition, there are charts to show L4 OpenTelemetry metrics, including throughput (proxy.network.io), open connections (proxy.network.connection.count), resets, timeouts, and TLS failures. See the [metrics reference](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/metrics-reference) for the full list.

![4 - NSM Active Discovered Resources](https://storage.googleapis.com/gweb-cloudblog-publish/images/4_-_NSM_Active_Discovered_Resources.max-1000x1000.png)

Active discovered resources and one-hop service dependency map in Network Services Monitoring, showing Layer 4 traffic volume, error counts, and App Hub service context.

#### 2. Drilling down into VPC Flow Logs

When Layer 4 metrics flag resets, timeouts, or TLS failures, you can investigate network flow data in one click. If you have VPC Flow Logs and [Flow Analyzer](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/overview) enabled, clicking **view VPC Flow Logs** opens a pre-filtered query to that service and time window.

Shared App Hub application and workload IDs appear beside GKE cluster, namespace, workload, pod, node, 5-tuple IP/port, and subnet metadata, so service owners and network admins can inspect pod-to-pod flows — for example, a product’s pod, to a frontend pod.

You can also **run Connectivity Tests** in the flow details panel to inspect firewall rules, GKE network policies, and routes with [Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview).

![5 - NSM VPC Flow Logs Drilldown (Flow Analyzer)](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/5_-_NSM_VPC_Flow_Logs_Drilldown_Flow_Analyzer.gif)

Flow details in Flow Analyzer launched from Network Services Monitoring, showing pod-to-pod VPC Flow Logs enriched with App Hub and GKE metadata alongside the ability to “Run Connectivity Tests” in-context.

### **Get started today**

Try [Network Services Monitoring](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/overview) in preview on GKE ambient networking clusters:

1. Enable the Telemetry API telemetry.googleapis.com and Cloud Monitoring API monitoring.googleapis.com, then label your namespace with **networking.gke.io/dataplane-mode=ambient** and **networking.gke.io/ambient-network-metrics=enabled**
2. Open [Network Services Monitoring](https://console.cloud.google.com/net-intelligence/service-monitoring/active-services) under **Network Intelligence Center** in the Google Cloud console.
3. [Optional] Enable [VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/using-flow-logs) and [Flow Analyzer](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/enable-log-analytics) to drill-down into VPC Flow Logs data.
4. Inspect dependency maps, enable alerts, or click **view VPC Flow Logs** to analyze flows.
5. View the [GKE ambient networking setup guide](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/prepare-ambient-networking).

To learn more, read the [ambient networking blog](https://cloud.google.com/blog/products/networking/ambient-networking-for-gke-sidecarless-service-mesh) and the Network Services Monitoring [documentation](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/overview).
