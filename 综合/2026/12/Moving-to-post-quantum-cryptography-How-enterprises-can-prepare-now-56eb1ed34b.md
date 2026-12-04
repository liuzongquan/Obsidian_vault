---
title: "Moving to post-quantum cryptography: How enterprises can prepare now"
source: "Google Cloud Blog"
category: "综合"
score: 72
published: "2026-12-04T11:30:00+08:00"
link: "https://cloud.google.com/blog/products/identity-security/moving-to-post-quantum-cryptography-how-enterprises-can-prepare-now/"
tags: ["后量子密码", "PQC迁移", "Google Cloud"]
---

# Moving to post-quantum cryptography: How enterprises can prepare now

Google Cloud 结合 NSA 新指南，介绍企业迁移至 NIST 标准化后量子密码算法的步骤，并重申 2029 年完成迁移。

[阅读原文](https://cloud.google.com/blog/products/identity-security/moving-to-post-quantum-cryptography-how-enterprises-can-prepare-now/)

## 内容

On December 2, the National Security Agency (NSA) issued [new cybersecurity guidance](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) urging organizations to speed up their transition to post-quantum cryptography (PQC). While there is no immediate crisis, recent progress in human and agentic cryptanalysis underscores that organizations need practical, proven defenses to protect enterprise systems — like hybrid PQC deployments, cryptographic agility, and key rotation.

Google has long championed this work. In fact, since 2015, Google has been taking proactive steps to protect our systems from future quantum threats. We’ve integrated NIST-standardized PQC algorithms across our core infrastructure, consumer browsers, and cloud services, and earlier this year we proactively moved up our PQC migration timeline to 2029.

[Alongside our industry peers](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/), we strongly support this U.S. government guidance. Organizations should move to NIST-standardized PQC algorithms quickly, focusing on the most critical areas first, understanding that complete migration may take years to complete. To help everyone stay ahead, we’re continuing to share best practices, support public and private partners, and speed up parts of our transition plan.

### **Built for this transition**

We began early experiments to protect our systems in Chrome, later expanding to quantum-resilient encryption across our infrastructure. In [October 2025](https://cloud.google.com/blog/products/identity-security/how-were-helping-customers-prepare-for-a-quantum-safe-future?e=48754805), we laid out our phased customer approach across data in transit, digital signatures, and public key infrastructure (PKI). Earlier this year, we announced our [2029 PQC migration timeline](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) and published our [Google Cloud PQC roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap?e=48754805), alongside a [public Gemini Notebook](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-new-gemini-notebook-can-help-cisos-policymakers-prepare-for-pqc) to help CISOs and policymakers turn PQC research into action.

![pqc radar](https://storage.googleapis.com/gweb-cloudblog-publish/images/pqc_radar.max-1000x1000.png)

Visualization of our Google Cloud PQC roadmap. Our efforts converge in 2029, and extend beyond it.

Because we started early, core protections are already running in production — and you can use these additional capabilities today.

### **What Google Cloud customers can use today**

To address immediate [Store Now, Decrypt Later](https://www.ietf.org/archive/id/draft-reddy-uta-pqc-app-03.html#name-timeline-for-transition) (SNDL) risks — where adversaries harvest encrypted traffic or keys today to decrypt them later — and build cryptographic agility, Google already provides capabilities that help organizations to inventory cryptographic assets, establish quantum-resistant TLS connections; build, use, and manage PQC keys; and develop post-quantum custom software.  

Google protects data in transit with post-quantum cryptography across the full journey for users and customers: from devices (Android) and the browser ([Google Chrome](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)), to collaboration (Google Workspace, including Gmail SMTP), into cloud services (`google.com`, `*.googleapis.com`, [Google Cloud load balancers](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls)), and internally within our cloud network. To build on that foundation today:

* **Map your cryptographic inventory:** Build a cryptographic bill of materials (CBOM) of legacy algorithms, keys, and certificates so you can prioritize high-risk assets first. Start with [Cloud Asset Inventory](https://docs.cloud.google.com/asset-inventory/docs/search-resources) for resource discovery, the Cloud KMS [asymmetric PQC insights dashboard](https://docs.cloud.google.com/kms/docs/view-pqc-insights) for keys, and [Wiz for PQC Readiness](https://www.wiz.io/blog/wiz-pqc-readiness-cryptographic-agility) for continuous cloud and hybrid visibility.
* **Lock down data in transit:** Upgrade your application clients to TLS 1.3 with hybrid key exchange (`X25519MLKEM768`) to defend against passive traffic harvesting without breaking older clients (and configure `ML-KEM-1024` in Chrome where enterprise compliance requires it). Enable organization policies to [restrict TLS versions](https://docs.cloud.google.com/docs/security/compliance/restrict-tls-version) to TLS 1.3 and route access through [Google Cloud load balancers](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls).
* **Build cryptographic agility:** Update to the latest Google Cloud SDKs. gCloud CLI and Terraforms,  so your teams can adapt to evolving standards without rewriting apps. Adopt [Google Tink](https://developers.google.com/tink/what-is) to turn PQC signing transitions into standard key rotations, and use Cloud KMS [quantum-safe key import](https://docs.cloud.google.com/kms/docs/quantum-safe-key-import) (HPKE) to protect long-lived key material in transit.
* **Validate early and get guidance:** Test existing applications against our quantum-safe APIs and load balancers to catch bottlenecks before they hit production. Use our [Gemini Notebook for tailored PQC guidance](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-new-gemini-notebook-can-help-cisos-policymakers-prepare-for-pqc), or engage Google Cloud's [Professional Services Organization](https://cloud.google.com/consulting) (PSO) for hands-on migration support.

As you take these steps, ensure that you include your vendors and integrate PQC preparedness into your third-party risk-management program. [Mandiant consulting services](https://cloud.google.com/security/contact/mandiant-consulting?e=48754805) are also available for further help and advice around your PQC transition.

### **What’s next for PQC**

We continue to evaluate where further acceleration is warranted across both customer-facing and internal services as research and standards evolve. For details on our roadmap, CISO and board guidance, and migration playbooks, visit our [post-quantum cryptography hub](https://cloud.google.com/security/resources/post-quantum-cryptography).

The default capabilities described above follow broad NIST PQC standards designed for commercial and public internet interoperability. Contact your Google Cloud account team for strict CNSA 2.0 architecture guidance.
