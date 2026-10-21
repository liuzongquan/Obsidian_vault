---
title: "Hardware-backed security at global scale: Confidential G4 with NVIDIA Blackwell is GA"
source: "Google Cloud Blog"
category: "综合"
score: 75
published: "2026-10-21T19:30:00+08:00"
link: "https://cloud.google.com/blog/topics/ai-infrastructure/confidential-g4-gpus-are-ga/"
tags: ["Confidential G4", "Blackwell", "机密计算"]
---

# Hardware-backed security at global scale: Confidential G4 with NVIDIA Blackwell is GA

Google Cloud宣布基于NVIDIA RTX PRO 6000 Blackwell的Confidential G4实例正式可用，覆盖36个区域并支持GKE节点。

[阅读原文](https://cloud.google.com/blog/topics/ai-infrastructure/confidential-g4-gpus-are-ga/)

## 内容

Bringing autonomous agents into production means processing sensitive data and valuable intellectual property in real time. Protecting proprietary model weights, user prompts, and generated outputs requires security that safeguards data while it is actively being computed.

As part of our efforts to enable your enterprise securely, today we are announcing that Confidential Computing on Google Cloud’s G4 instances enabled by NVIDIA RTX PRO 6000 Blackwell Server edition GPUs is now generally available. This release integrates NVIDIA Confidential Computing directly into [Google Cloud's AI Hypercomputer](https://cloud.google.com/ai-infrastructure), delivering the dynamic performance needed to scale without compromising privacy.

When we announced [Confidential G4 in preview](https://cloud.google.com/blog/products/identity-security/verifiable-trust-in-the-ai-era-whats-new-in-confidential-computing?e=48754805) earlier this year, we talked about its global footprint and scale. Today, these instances are generally available across [36 zones](https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/supported-configurations#g4-machine-type), using [multiple consumption models](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#consumption_option_availability_by_machine_type), on [Compute Engine VMs](https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/create-a-confidential-vm-instance-with-gpu) and [GKE nodes](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/gpus-confidential-nodes).

In addition, support for [Confidential Space](https://docs.cloud.google.com/confidential-computing/confidential-space/docs/confidential-space-overview) enabling secure multi-party data sharing is rolling out to general availability in the coming weeks.

### **Protecting sensitive data and models at low latency**

Protecting data in use shouldn't mean sacrificing GPU throughput or operational agility. By combining non-exportable hardware keys, verifiable remote attestation, and transparent memory encryption, Confidential G4 helps organizations maximize their investments in agentic and inference workloads. Enterprises can keep costs low while meeting strict regulatory and compliance requirements.

“As organizations deploy AI across increasingly complex cloud, on-premises, and agentic environments, protecting sensitive data is critical. Enterprises must also ensure that AI systems operate securely and consistently with their policies. Google Cloud Confidential G4 VMs powered by NVIDIA RTX PRO 6000 Blackwell GPUs provide a powerful foundation for privacy-preserving AI and AI operations. Confidential Core AI builds on Google Cloud to transform enterprise principles, policies, and operating requirements into real-time safeguards that monitor and govern AI agents, models, data, and tools. Together, these capabilities enable organizations to scale trusted AI on Google Cloud while maintaining control, confidentiality, and accountability.” **- Taher Behbehani, Founder and CEO, Confidential Core AI**

Additional benefits for enterprise AI workloads include:

* **End-to-end confidentiality and isolation:** Encrypt data and model parameters in hardware-enforced execution environments to shield intellectual property and customer inputs from host system administrators, hypervisors, and access by cloud providers.
* **Verifiable cryptographic trust:** Use hardware-rooted remote attestation to verify code, platform configuration, and environment integrity before releasing sensitive datasets and running workloads.
* **No code refactoring:** Deploy models out of the box using standard Ubuntu OS images, NVIDIA drivers, and NVIDIA CUDA-X libraries without application changes or custom builds.

For Polaris Cloud, this ease of deployment was transformational. 

“Polaris builds workspaces for AI agents, and our customers need to know where an agent's work actually ran and that it was cryptographically isolated along the way. Google Cloud Confidential G4 has been a game changer for that. We get hardware-backed provenance from the NVIDIA RTX PRO 6000 Blackwell GPU, which we bind into the receipt customers get back with their results. Virtually nothing else changed: same G4 image, same NVIDIA driver, same container runtime, one flag at launch, same performance. Overnight it upgraded our customer promise from 'we run your agent' to 'every workload you run with us is verifiable.” **- Fred Esere, Founder and CEO, Polaris Cloud**

* **Multi-party data collaboration:** Run collaborative analytics and joint model training securely using Confidential Space. Multiple parties can combine sensitive datasets without revealing underlying private data to each other.

“Enterprises need to put their most valuable data to work with AI while protecting it during processing. NVIDIA Confidential Computing brings hardware-backed protection to GPU-accelerated workloads, helping safeguard sensitive data and proprietary models while in use. Together with Google Cloud, we’re bringing NVIDIA Blackwell performance and these security capabilities to Confidential G4 VMs so organizations can scale production AI with high performance and verifiable protection.” **- Dave Salvator, Director of Accelerated Computing Products, NVIDIA**

### **Testing performance**

To understand the operational impact of memory encryption, we analyzed Confidential G4 instances against standard, non-confidential G4 instances on the g4-standard-48 machine shape. Our testing focused on widely adopted open-weight models that customers frequently deploy on single-GPU instances for their own inference pipelines.

Benchmarking across popular models including Llama 3, Llama 3.3, Resnet-50, and SDXL shows that **Confidential G4 delivers performance on par with standard G4 instances for AI inference workloads, with less than 3.5% degradation in throughput** (measured in tokens or images per second).

Note:Performance results are based on specific testing conditions and configurations. Individual workload performance may vary based on system setup, hardware choice, and software environment.

Our analysis can help you move fast while protecting sensitive data and meeting compliance requirements — a trade-off that real-world deployments are already validating.

”We benchmarked Google Cloud's Confidential G4 against a standard G4 running identical software on our workloads. We found that for a modest 5.2% increase in end-to-end latency, we get a hardware-level assurance that ensures unauthorized users outside our users' attested environment cannot eavesdrop on their conversations. We'd make that trade every time; our users get the convenience of the cloud with the privacy of on-premises.” **- Andy Qin, CEO, [Vertebrae](https://vertebrae.ai/)**

### **Getting started with Confidential G4s**

With Confidential G4, improving enterprise security during model execution and agentic workloads doesn't require sacrificing performance, flexibility, or operational simplicity. By providing verifiable trust and robust hardware isolation with near-zero throughput degradation, organizations can securely deploy high-value models and protect critical data assets at cloud scale.

Get started today by following the [Confidential VM with GPU documentation](https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/create-a-confidential-vm-instance-with-gpu).
