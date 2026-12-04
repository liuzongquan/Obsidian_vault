---
title: "How GKE customers use Managed Lustre to keep accelerators busy during AI training and inference"
source: "Google Cloud Blog"
category: "人工智能"
score: 78
published: "2026-12-05T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/containers-kubernetes/ai-training-and-kv-cache-inference-on-gke-with-managed-lustre/"
tags: ["Managed Lustre", "GKE", "KV缓存"]
---

# How GKE customers use Managed Lustre to keep accelerators busy during AI training and inference

Google Cloud 介绍 GKE 客户用 Managed Lustre 支持多节点 AI 训练与长上下文推理的 KV 缓存。

[阅读原文](https://cloud.google.com/blog/products/containers-kubernetes/ai-training-and-kv-cache-inference-on-gke-with-managed-lustre/)

## 内容

As enterprise AI usage evolves from isolated model experiments to massive multi-node training runs and long-context agentic inference, the primary bottleneck shifts from raw compute to intensive data movement. GPUs and TPUs process data at extraordinary speeds but frequently sit idle when loading datasets for distributed training. Furthermore, their processing pipelines face severe external network bottlenecks during burst checkpoint writes, and internal memory-bandwidth bottlenecks when forced to recompute millions of context tokens during multi-turn inference.

Historically, infrastructure teams tried to paper over these I/O bottlenecks with siloed, node-local NVMe SSDs. While local NVMe drives deliver fast point-to-point reads on a single GPU-based machine, they introduce severe architectural friction in Kubernetes clusters: Capacity is trapped in individual hosts, pods must copy or shard data across nodes before workloads can begin, and any node preemption wipes out local state. Meanwhile, memory is only getting more scarce.

[**Google Cloud Managed Lustre**](https://cloud.google.com/products/managed-lustre), built in partnership with DDN and natively integrated with Kubernetes via the **Google Kubernetes Engine (GKE)** [Managed Lustre CSI driver](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/managed-lustre), eliminates that trade-off. By delivering up to 10 TB/s of linear throughput — fast enough to write or restore a multi-terabyte model checkpoint across thousands of nodes in seconds — and a single POSIX namespace that scales up to 80.1 PiB, Managed Lustre easily accommodates tens of trillions of training tokens and massive, cluster-wide KV caches across high-density GKE clusters. And while object storage excels at streaming large sequential files, advanced AI architectures read millions of small files randomly, burst terabytes of synchronous checkpoint writes simultaneously, and share hot states between training and inference in real time. As a high-performance file system, however, Managed Lustre keeps accelerators saturated.

Here is a deep dive into how several customers are using Managed Lustre with GKE to transform distributed training and inference economics. 

### **Multi-node AI training on GKE**

#### **Fast checkpointing, random I/O, and resilient Spot GPUs at Atlassian**

In multi-node distributed training, keeping GPUs and TPUs busy comes down to solving two storage challenges: feeding workers with shuffled training batches (often containing millions of smaller files), and saving frequent checkpoints across every node at the same time.

To bypass the latency of object storage, ML teams often manually stage datasets onto ephemeral node-local NVMe SSDs, forcing expensive accelerators to sit idle during lengthy data-copy phases. This local-copy model further creates operational risk, as any GKE pod reschedule or Spot accelerator preemption completely wipes the host’s local drives and triggers an expensive training rerun and a tedious data reload. We eliminate the staging phase entirely with **Managed Lustre**, replacing isolated local SSDs with a shared, high-performance POSIX namespace that streams data directly to accelerators at sub-millisecond latencies. And, by decoupling storage from compute, rescheduled pods can instantly mount the active volume and resume training, bypassing the local copy phase altogether and slashing recovery times to minutes.

For **Atlassian**, transitioning multi-node PyTorch distributed training on GKE from an NVMe-based setup to Managed Lustre fundamentally changed both cluster reliability and accelerator efficiency:

“Managed Lustre enabled Atlassian to build an efficient and reliable multi-node training system that leverages preemptible GPUs. Lustre turned preemption events from costly training reruns into manageable, five-minute restores. For our multi-node AI training on GKE, having a single shared storage layer across pods is the difference between workloads that stall on data transfers and workloads that scale cleanly — delivering nearly 5x higher throughput and 70% better GPU utilization, as compared to an NVMe-based system. It's now our default storage layer for distributed training at Atlassian.” - **Vishal Natani**, Senior ML Engineering Manager, ML Platform, Atlassian

Atlassian's experience highlights three architectural advantages that GKE and Managed Lustre deliver out of the box:

* **Unlocking Spot GPU economics with five-minute restores**: Because Managed Lustre stripes data across parallel Object Storage Targets (OSTs) with up to 1,000 MB/s/TiB of all-flash throughput, all training pods write and read checkpoints concurrently without a "thundering herd" bottleneck. In our benchmarks, Managed Lustre protects training workloads by saving progress 5.6x faster than other solutions.
* **Eliminating data transfer stalls for nearly 5x higher throughput and 70% better GPU utilization**: Instead of copying datasets to local NVMe drives on every node or streaming over high-latency mounts, every GKE pod reads directly from a single shared POSIX namespace with sub-millisecond latency. Across customer workloads and benchmarks, this shared architecture consistently unlocks trapped GPU-based compute.
* **Kubernetes-native operations at scale**: With the [GKE Managed Lustre CSI driver](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/managed-lustre), platform teams provision and attach Lustre volumes declaratively using standard Kubernetes `StorageClass` and `PersistentVolumeClaim` manifests across both **Container-Optimized OS (COS)** and **Ubuntu** node pools.

#### **Accelerated checkpoint handoffs and regional hot caching at Harmonic**

High-performance checkpoints support rapid handoffs between training and downstream inference, helping ensure expensive accelerators do not sit idle during phase transitions. Without a fast shared tier, GPUs can waste critical compute cycles stalled on slow I/O when reloading model states between runs. Harmonic eliminates this bottleneck by leveraging Managed Lustre as a regional hot cache to accelerate iteration cycles in advanced reasoning model development:

“Managed Lustre has eliminated at least 50% of the interruptions we experience when running training experiments for mathematical reasoning models, allowing us to run twice as many experiments. We’ve integrated the service as a regional cache for hot checkpoints and achieved faster, more reliable, and more convenient startup and checkpoint persistence. In our workflow, training jobs write checkpoints that subsequent inference or new training jobs consume in an offline system, resulting in up to a 15x increase in data retrieval speed and a 50+% decrease in startup time.The ability to use Lustre as a reliable mounted filesystem with solid performance out of the box has enabled our research team to be more self-sufficient in experimentation with new training technologies, allowing for easily twice as many iteration cycles while maintaining superior performance over fetching the same data from other storage options.” -  **Riley Patterson**, Infrastructure Lead, Harmonic

### **Long-context inference: Accelerating KV Cache offloading on GKE**

Another common customer problem is how to speed up inference on existing accelerators. Long-context inference scenarios — scaling up to millions of tokens — frequently stall because expensive accelerators have to recalculate previously determined values. When a model processes a long prompt or a multi-turn agent session, it builds a Key-Value (KV) cache. That cache lives in GPU or TPU memory, which fills up fast. You can offload it to host RAM, but that is limited to 1–2 TB per machine and other pods or machines cannot see it.

When the next request lands on a different pod, the model is forced to recompute the same tokens from scratch, leaving the accelerator idle while it re-runs redundant context. By mounting one Managed Lustre volume across your GKE inference pods running [llm-d 1.0](https://cloud.google.com/blog/topics/ai-infrastructure/llm-d-1-0-an-open-source-stack-for-distributed-inference), every pod can reuse the same cache via a shared, three-tier memory hierarchy: **GPU/TPU HBM → Host CPU RAM → Managed Lustre**.

#### **Benefits of Managed Lustre for agentic workloads on Kubernetes:**

* **Built for small-chunk random I/O:** Inference engines partition KV caches into thousands of small chunk files (typically 10 MiB to 64 MiB) to match partial prompt prefixes. Because retrieving a prefix must outpace accelerator recomputation, Managed Lustre's sub-millisecond random read latency and parallel striping deliver the precise, high-concurrency throughput profile required to bypass the I/O bottleneck.
* **TCO benefits:** Multi-node GKE benchmarks serving Llama-3.3-70B across an A3 Mega cluster (48x NVIDIA H100 GPUs) with 50K-token prompts (95% prefix-cache hit rate) show that offloading shared KV caches to Managed Lustre achieves [over 50% TCO savings and cuts GPU-hour requirements by nearly 60%](https://cloud.google.com/blog/topics/developers-practitioners/scaling-llm-inference-multi-node-kv-cache-offloading-with-gke-managed-lustre). This setup leverages the open-source [llm-d native filesystem connector (llmd-fs-connector)](https://llm-d.ai/blog/native-kv-cache-offloading-to-any-file-system-with-llm-d) and a distributed PVC Evictor to automatically garbage-collect Least-Recently-Used (LRU) chunks.
* **Increased generation speed and output:** By eliminating the recomputation cycles that keep accelerators stalled, this multi-tier storage architecture shifts the performance curve during high-concurrency, long-context serving. This directly translates to higher total token throughput (more tokens per second) and a significantly lower Time-to-First-Token (TTFT).
* **Unified, open-source portability:** Integrating with the open-source llm-d 1.0 stack eliminates vendor lock-in. Platform teams can freely swap their preferred serving frameworks (such as vLLM or SGLang) and target hardware architectures (GPUs or Cloud TPUs) while relying on open, storage-backed standards to manage large-scale context states.

### **Get started today**

Whether you’re scaling multi-node training on Spot GPUs like Atlassian, accelerating model weights and checkpointing like Harmonic, or offloading long-context KV caches across GKE GPUs and Cloud TPUs, Managed Lustre gives your cluster a single, high-speed data plane. For more information, check out the following resources:

**Explore the architecture and best practices**:

* [5 best practices for Managed Lustre on Google Kubernetes Engine](https://cloud.google.com/blog/products/containers-kubernetes/gke-managed-lustre-csi-driver-for-aiml-and-hpc-workloads)
* [Optimize AI and ML workloads with Google Cloud Managed Lustre (Reference Architecture)](https://docs.cloud.google.com/architecture/optimize-ai-ml-workloads-managed-lustre)
* [Choosing Google Cloud Managed Lustre for your external KV Cache](https://cloud.google.com/blog/products/storage-data-transfer/choosing-google-cloud-managed-lustre-for-your-external-kv-cache)
* [Boosting LLM Performance with Tiered KV Cache on Google Kubernetes Engine](https://cloud.google.com/blog/products/containers-kubernetes/boosting-llm-performance-with-tiered-kv-cache-on-google-kubernetes-engine)

**Try it hands-on**:

* [GKE Managed Lustre CSI Driver Documentation](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/managed-lustre) & [Multi-NIC Configuration Guide](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/lustre-csi-driver-new-volume)
* [Announcing llm-d 1.0 on Google Cloud](https://cloud.google.com/blog/topics/ai-infrastructure/llm-d-1-0-an-open-source-stack-for-distributed-inference) & [llm-d Tiered Prefix Cache Guide](https://llm-d.ai/docs/dev/well-lit-paths/foundations/tiered-prefix-cache)
* [Codelab: Scale Reinforcement Learning with GKE and Managed Lustre](https://codelabs.developers.google.com/codelabs/next26-rl-gke-lustre)

[Related Article

#### 5 best practices for Managed Lustre on Google Kubernetes Engine

Learn 5 best practices for using GKE Managed Lustre to accelerate AI and HPC workloads

Read Article](https://cloud.google.com/blog/products/containers-kubernetes/gke-managed-lustre-csi-driver-for-aiml-and-hpc-workloads/)
