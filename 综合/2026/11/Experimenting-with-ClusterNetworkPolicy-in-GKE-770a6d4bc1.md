---
title: "Experimenting with ClusterNetworkPolicy in GKE"
source: "Google Cloud Blog"
category: "综合"
score: 70
published: "2026-11-11T00:00:00+08:00"
link: "https://cloud.google.com/blog/topics/developers-practitioners/experimenting-with-clusternetworkpolicy-in-gke/"
tags: ["GKE", "ClusterNetworkPolicy", "LLM推理安全"]
---

# Experimenting with ClusterNetworkPolicy in GKE

Google Cloud介绍GKE三层优先级的集群级网络策略，用于限制LLM命名空间流量与元数据访问。

[阅读原文](https://cloud.google.com/blog/topics/developers-practitioners/experimenting-with-clusternetworkpolicy-in-gke/)

## 内容

Standard [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) limit you to applying policies at the namespace level, but [ClusterNetworkPolicy (CNP)](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-cluster-network-policy) lets you apply granular networking policies across an entire cluster. When you use CNP, you can easily scale security and governance policies. Recently, I experimented with this functionality in [Google Kubernetes Engine (GKE)](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview) and saw the benefits for myself.

In this post, we'll explore using CNP to control traffic to an LLM and cluster. If you want to jump right into a hands-on lab, check out this Codelab: [Secure AI Inference Workloads with GKE ClusterNetworkPolicy](https://codelabs.developers.google.com/codelabs/inference-gke-clusternetworkpolicy).

## **How CNP works**

**CNP** follows a [three-tier](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-cluster-network-policy#policy_evaluation_hierarchy) flow with a precedence match:

1. **Admin tier (top precedence)**: Cluster administrator enforces mandatory security rules that can't be bypassed (for example, blocking metadata access).
2. **Network policy tier (middle precedence)**: Standard namespace-scoped policies that are managed by application teams to control ingress and egress for their microservices.
3. **Baseline tier (bottom precedence)**: Cluster administrator establishes fallback defaults (for example, a default-deny posture across namespaces).

## **Design pattern example**

The aim of the [experiment in the Codelab](https://codelabs.developers.google.com/codelabs/inference-gke-clusternetworkpolicy#0) is to restrict traffic to the LLM namespace, allow only authorized clients, and prevent cluster-wide access to the metadata API except for DNS port 53. It uses these services:

* [**Virtual Private Cloud (VPC)**](https://docs.cloud.google.com/vpc/docs/create-modify-vpc-networks): Provides private networking, subnets for pods and services, and secure outbound egress via Cloud NAT.
* [**TPU v5e**](https://docs.cloud.google.com/tpu/docs/v5e): High-efficiency accelerator hardware (2x2 topology) running optimized model inference.
* **GKE**: Managed Kubernetes platform that's powered by GKE Dataplane V2 (eBPF) to enforce multi-tier networking policies.
* [**Gemma 4 (****google/gemma-4-E2B-it****)**](https://huggingface.co/google/gemma-4-E2B-it): Lightweight open model served with vLLM to act as a sensitive AI workload.
* **ClusterNetworkPolicy (CNP)**: Cluster-wide policies that let administrators enforce mandatory administrator and baseline guardrails across all namespaces.
* [**NetworkPolicies**](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/network-policy): Standard namespace-scoped rules that let developers grant access to authorized clients.
* **Cloud Logging /** [**GKE Network Policy Logging**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/network-policy-logging?utm_campaign=CDR_0x78e4a6e6_default_b565725300&utm_medium=external&utm_source=lab): Captures real-time packet verdicts (`allow`/`deny`) and policy audit trails.

![clusternetworkpolicy-flow](https://storage.googleapis.com/gweb-cloudblog-publish/images/clusternetworkpolicy-flow.max-1000x1000.png)

## **Putting it together: Setup overview**

Setting up this environment begins with building a custom private network infrastructure and deploying your TPU-enabled clusters:

1. **Custom VPC & Cloud NAT**: Establish a custom VPC with a dedicated subnet that hosts primary nodes, plus secondary CIDR IP address ranges for GKE pods (`10.20.0.0/16`) and services (`10.30.0.0/20`). A Cloud Router and Cloud NAT are configured to handle secure outbound egress for nodes while blocking inbound internet exposure.
2. **GKE Standard cluster**: Spin up a Standard GKE cluster running GKE Dataplane V2 (`ADVANCED_DATAPATH`). GKE Dataplane V2 acts as the core engine that leverages eBPF under the hood to enforce both standard and cluster-scoped policies dynamically.
3. **Dedicated TPU v5e node pool**: Provision a node pool featuring `ct5lp-hightpu-4t` machines arranged in a 2x2 topology slice. The nodes carry a dedicated taint (`google.com/tpu=present:NoSchedule`) to ensure that only accelerator workloads run on them.
4. **Deploying the Gemma 4 workload**: Isolate the pods by creating three distinct namespaces:

   * `gemma-llm` (`tier: ai-core`): Serves the lightweight Gemma 4 model using the high-performance `vllm/vllm-tpu:latest` engine on port 8000.
   * `client-ns` (`tier: app-frontend`): Runs the authorized chat client that must query the model.
   * `untrusted-tenant` (`tier: untrusted`): Represents an unauthorized probe container simulating a rogue client.

## **Securing the LLM and metadata: Code walkthrough**

By default in Kubernetes, all cross-namespace and egress traffic is open. To enforce a defense-in-depth posture, we apply network policies across the GKE evaluation tiers.

### **Step 1: Establish zero-trust posture (baseline tier)**

To deny all unauthorized ingress cluster-wide, the cluster administrator applies a ClusterNetworkPolicy at the baseline tier. This tier acts as a fallback safety net.

code\_block
:   <ListValue: [StructValue([('code', 'apiVersion: policy.networking.k8s.io/v1alpha2\r\nkind: ClusterNetworkPolicy\r\nmetadata:\r\n name: baseline-default-deny\r\nspec:\r\n tier: Baseline\r\n priority: 1000\r\n subject:\r\n namespaces: {}\r\n ingress:\r\n - name: allow-dns-ingress\r\n action: Accept\r\n from:\r\n - namespaces: {}\r\n protocols:\r\n - udp:\r\n destinationPort:\r\n number: 53\r\n - tcp:\r\n destinationPort:\r\n number: 53\r\n - name: baseline-deny-cross-ns\r\n action: Deny\r\n from:\r\n - namespaces: {}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f4345f5e390>)])]>

#### **How it works**

* **Precedence placement**: Setting `tier: Baseline` places this policy at the very bottom of the GKE evaluation chain, and the `priority: 1000` value orders it within that tier. It only processes traffic that hasn't matched a rule in any higher tier.
* **Global target**: Specifying `subject.namespaces: {}` ensures that this fallback applies globally to every pod in every namespace.
* **DNS isolation exemption**: The first ingress rule accepts incoming DNS traffic on TCP and UDP port 53. Without this explicit exemption, cluster-wide DNS resolution would fail.
* **Fallback deny**: The second rule matches any incoming pod-to-pod connection attempt and drops it. At this stage, both the `client-ns` and `untrusted-tenant` namespaces are blocked from contacting Gemma.

### **Step 2: Delegate access to developers (networkpolicy tier)**

With the baseline default-deny active, the application team that manages `gemma-llm` can safely delegate access to legitimate clients. They define a standard namespace-scoped `NetworkPolicy` to allow incoming port 8000 traffic from `rag-agent` pods in the`client-ns` namespace.

code\_block
:   <ListValue: [StructValue([('code', 'apiVersion: networking.k8s.io/v1\r\nkind: NetworkPolicy\r\nmetadata:\r\n name: allow-rag-client\r\n namespace: gemma-llm\r\nspec:\r\n podSelector:\r\n matchLabels:\r\n app: gemma-service\r\n policyTypes:\r\n - Ingress\r\n ingress:\r\n # Explicitly permit ingress only from pods matching app: rag-agent in client-ns\r\n - from:\r\n - namespaceSelector:\r\n matchLabels:\r\n kubernetes.io/metadata.name: client-ns\r\n podSelector:\r\n matchLabels:\r\n app: rag-agent\r\n ports:\r\n - protocol: TCP\r\n port: 8000'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f434743eb50>)])]>

#### **How it works**

* **Developer control**: This resource resides within the `gemma-llm` namespace and it's managed directly by the developer, matching the GKE focus on operational separation.
* **Middle precedence matching**: Standard Kubernetes `NetworkPolicies` map directly to the NetworkPolicy Tier. Because this tier is evaluated before the baseline tier, incoming TCP packets from the authorized client to port 8000 match this rule and are immediately accepted.
* **Fall-through block**: Connections that originate from the `untrusted-tenant` namespace fail to match this rule, pass through to the baseline tier, and are dropped.

### **Step 3: Enforce global egress guardrails (admin tier)**

By default, Pods can query the GKE link-local Compute Engine metadata server (`169.254.169.254`). Those queries expose instance metadata and potentially high-privilege service account tokens. To lock this down, the cluster administrator applies an egress guardrail at the highest tier in the GKE hierarchy.

code\_block
:   <ListValue: [StructValue([('code', 'apiVersion: policy.networking.k8s.io/v1alpha2\r\nkind: ClusterNetworkPolicy\r\nmetadata:\r\n name: admin-global-guardrails\r\nspec:\r\n tier: Admin\r\n priority: 10\r\n subject:\r\n namespaces: {} # Targets every namespace in the cluster\r\n ingress:\r\n # Delegate all ingress decisions down to developer and baseline tiers\r\n - name: delegate-all-ingress\r\n action: Pass\r\n from:\r\n - namespaces: {}\r\n egress:\r\n # Allow DNS resolution so pods can locate endpoints\r\n - name: allow-all-dns\r\n action: Accept\r\n to:\r\n - networks:\r\n - 0.0.0.0/0\r\n protocols:\r\n - udp:\r\n destinationPort:\r\n number: 53\r\n - tcp:\r\n destinationPort:\r\n number: 53\r\n # Hard deny on the Compute Engine metadata server\r\n - name: block-metadata-server-global\r\n action: Deny\r\n to:\r\n - networks:\r\n - 169.254.169.254/32\r\n # Delegate remaining egress traffic to lower tiers\r\n - name: delegate-other-egress\r\n action: Pass\r\n to:\r\n - namespaces: {}'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f434743dc10>)])]>

#### **How it works**

* **Admin tier precedence**: Deploying this policy in the admin tier ensures that it's evaluated first, and priority 10 orders it within that tier. GKE processes this policy before standard NetworkPolicies and baseline rules.
* **Controlled delegation**: The `delegate-all-ingress` and `delegate-other-egress` rules have an `action: Pass` directive that instructs the engine to forward evaluation down to the next tier for remaining in-cluster traffic.
* **Inviolable guardrail**: When any pod attempts to query `169.254.169.254/32` on non-DNS ports, the query matches the `block-metadata-server-global` rule and it's dropped. Because this drop occurs at the top admin tier, it can't be bypassed or overridden, even if a namespace developer deploys an allow-all egress policy.

## **Verifying with Observability for GKE**

Verifying and auditing security policies is straightforward using the built-in telemetry capabilities of GKE Dataplane V2:

* **Hubble eBPF streams**:Provides real-time, kernel-level packet inspection without injecting sidecars. Administrators can stream live network flows to observe policy verdicts as they happen, making it easy to validate allowed communication paths and identify dropped packets immediately.
* **GKE Network Logging and Cloud Logging**: Automatically exports structured connection telemetry and policy enforcement verdicts directly into Cloud Logging. Teams can filter and alert on policy decisions using attributes such as `disposition="deny"`, source/destination namespaces, and `jsonPayload.policies[0].name` to maintain audit compliance and investigate blocked connection attempts.

CNP can be useful and, as always, when you use it in your production environment, you'll need to plan and design the rules based on your setup.

## **Next steps**

Take a deeper dive and find more information on these features:

* [ClusterNetworkPolicy in GKE: Balancing control and autonomy for your microservices](https://cloud.google.com/blog/products/networking/new-clusternetworkpolicy-in-gke)
* [Configuring GKE ClusterNetworkPolicy](https://cloud.google.com/kubernetes-engine/docs/how-to/configure-cluster-network-policy)

Want to ask a question, find out more, or share a thought? Connect with me on [LinkedIn](https://www.linkedin.com/in/ammett/)!
