---
title: "How Confidential Agents can help you achieve continuous compliance"
source: "Google Cloud Blog"
category: "综合"
score: 78
published: "2026-12-03T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/identity-security/how-confidential-agents-can-help-you-achieve-continuous-compliance/"
tags: ["Confidential Agents", "TEE", "合规审计"]
---

# How Confidential Agents can help you achieve continuous compliance

谷歌开源agentic合规桥参考实现，用硬件TEE与MCP在隔离环境中跑合规Agent并生成可验证审计轨迹。

[阅读原文](https://cloud.google.com/blog/products/identity-security/how-confidential-agents-can-help-you-achieve-continuous-compliance/)

## 内容

Agents can help turn compliance regulation reviews and background checks into operational reality. They can help slash auditing costs and accelerate time-to-market, but they also introduce a security paradox: How do you trust an agent with sensitive data without exposing it to the host infrastructure, the model provider, or a malicious actor?  

To defend data against compromise, at Google Cloud we believe that security boundaries should be rooted in silicon. We combine hardware-enforced trusted execution environments (TEEs) with a verifiable model context protocol (MCP) architecture. 

Today, we’re outlining a paradigm for continuous, sandboxed regulatory compliance, open-sourced as reference implementation: the [agentic compliance bridge](https://github.com/project-oak/oak/tree/main/oak_gcp/examples/compliance). This framework provides agentic governance-as-a-service to support technical regulatory requirements — including GDPR data protection and EU AI Act data governance, and record-keeping that covers AI lineage, safety evaluations, and audit trails.  

The framework supports the broader regulatory compliance process by using agents and generating hardware-attested audit trails to make it easier for human auditors to verify that technical data protections were executed successfully at scale.

It allows you to run specialized compliance agents as confidential agents that execute inside hardware-isolated enclaves — to more effectively demonstrate responsibility and compliance across your AI systems. To operate successfully, organizations must prove that their AI models and agentic services can handle sensitive data in a private, unbiased, and compliant manner.

Google and the government of Spain tested the operationalization of the EU AI Act in the [EU AI Regulatory Sandbox](https://artificialintelligenceact.eu/article/57/) pilot. One of the conclusions was the need for scalable, automated compliance systems. Traditional manual audits are slow, expensive, and provide only a static, point-in-time snapshot, while agentic compliance loops are persistent, recursive, and high volume, rendering legacy compliance architecture insufficient.

### **The architecture of trust**

To run compliance agents autonomously, we use [Confidential Computing](https://confidentialcomputing.io/) to isolate agentic workloads inside hardware-enforced enclaves (TEEs). Queries and data are processed inside,   where the host operating system, the hypervisor, the virtual machine administrator, and the platform developers themselves are cryptographically locked out.

At its core, the secure enclave uses [remote attestation](https://confidentialcomputing.io/2024/10/02/what-is-remote-attestation-enhancing-data-governance-with-confidential-computing/) to generate a hardware-signed attestation report before any sensitive data is sent to the compliance tool. This report provides a cryptographic guarantee that the enclave is intact and running the exact, unmodified open-source code. 

If the code has been altered or the environment compromised, the attestation fails, and the data pipeline is severed automatically.

As automated governance evolves toward more autonomous workflows, where agents proactively support regulatory checks, the security requirements become more demanding. This specialized workflow requires an architecture capable of scaling autonomous verification safely. 

By isolating data-processing tools within hardware-enforced enclaves and routing them with a trusted agentic protocol, the sandboxed framework ensures that sensitive datasets don’t bleed into the host infrastructure or the underlying LLM during the compliance check. This architecture supports teams deploying high-risk autonomous agents that require continuous regulatory validation and unalterable auditability, without compromising data protection. 

### **Maintaining human oversight and control**

While hardware isolation locks out unauthorized host operators and platform developers, ultimate control remains firmly under human supervision. The TEE enclave acts as a secure vault that guarantees the agent's logic runs untampered within strict safety boundaries. 

If an unanticipated risk arises during execution, human operators retain the authority to instantly terminate the session by deleting the virtual vault. Before restarting, operators can deploy a freshly attested, patched version of the agent into the trusted environment.

### **The three core pillars**

The open-source reference implementation breaks down into three primary architectural components:

1. **Local agent**: Running on the customer's on-premise infrastructure, this component orchestrates the overall business workflow and acts as the gatekeeper for local enterprise data.
2. **Compliance bridge**: Operating as the TEE-based auditor and ledger, this component acts as the centralized validator that evaluates payloads against internal compliance policies and maintains an unalterable history of events.
3. **Trusted anonymization tool**: An attested MCP server running inside a TEE-based enclave. Crucially, this enclave is entirely stateless and ephemeral, with no user data stored or cached between interactions, and the environment is torn down completely after executing its specific processing task (such as data anonymization).

### **The verification and execution workflow**

Rather than relying on human promises, the system provides automated technical guardrails and verifiable audit evidence (such as automated PII sanitization, verifiable execution logs, and policy checks that support EU AI Act [Article 10 data governance](https://artificialintelligenceact.eu/article/10/) and [Article 12 record-keeping](https://artificialintelligenceact.eu/article/12/) requirements.)

[Oak GCP Compliance Example](https://youtube.com/watch?v=NxlPp6wOPcs)

#### Watch the technical demonstration of the agentic compliance bridge, ephemeral TEE enclave sandbox, and automated policy enforcement on YouTube

Here’s an example of a workflow:

code\_block
:   <ListValue: [StructValue([('code', '[ Local Agent ] [ Compliance Bridge ] [ Trusted Anonymization Tool ]\r\n | | |\r\n | 1. Submit Sensitive Data ---->| |\r\n | <--- 2. Verifiable Failure ---| |\r\n | | |\r\n | 3. Remote Attestation Handshake ------------------------------------>|\r\n | <--- 4. Cryptographic Proof of Integrity ----------------------------|\r\n | | |\r\n | 5. Establish E2E-Encrypted Channel & Send Sensitive Record --------->|\r\n | | | [Enclave executes]\r\n | | | [Data anonymized; logs wiped]\r\n | <--- 6. Return Anonymized Data --------------------------------------| [Enclave Instance Destroyed]\r\n | | |\r\n | 7.Re-Submit Anonymized Data ->| |\r\n | <--- 8. Policy Engine Passes -| |\r\n | & Logs to Ledger |'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd57eb54d50>)])]>

1. **The direct audit attempt**: The local agent attempts to submit raw, sensitive data directly to the compliance bridge for an audit. A local gatekeeper agent should either sanitize sensitive data before submitting to an external bridge, or perform remote attestation against the compliance bridge before transmitting any payload.
2. **The policy guardrail**: The compliance bridge analyzes the payload using its internal policy engine. Recognizing the presence of raw sensitive data or unmasked PII, it rejects the request and replies with a verifiable failure.
3. **The cryptographic handshake**: Realizing it must first sanitize the payload, the local agent initiates a connection with the trusted anonymization tool. Before sending data, it performs a remote attestation check.
4. **Verification**: The hardware enclave replies with a cryptographic proof proving that it is running the correct, unmodified, non-exfiltrating anonymization code.
5. **Secure processing**: Confident in the environment's integrity, the local agent establishes an end-to-end encrypted channel directly into the TEE enclave and transmits the sensitive record.
6. **Ephemeral execution and destruction**: The trusted anonymization tool performs the tokenization and masking inside its isolated TEE enclave and returns the clean, anonymized data. Immediately following the transfer, the enclave instance is completely deleted, providing a verifiably ephemeral trusted environment that leaves no residual data footprint.
7. **The compliant resubmission**: The local agent takes the newly anonymized data and re-submits it to the compliance bridge**,** which is typically run by a trusted third party.
8. **Commit to ledger**: Because the data has been stripped of prohibited elements, the compliance bridge's policy engine now passes. It officially logs the anonymized data alongside the entire cryptographic chain of events to an immutable compliance ledger.

To see the agentic compliance bridge in action, watch this [video demonstration](https://www.youtube.com/watch?v=NxlPp6wOPcs) of the remote attestation handshake, ephemeral TEE enclave sandbox, and automated policy enforcement.

### **Extending the ecosystem beyond anonymization**

Anonymization is only the first line of defense. The true power of the compliance bridge reference implementation lies in its extensibility. Because the interaction layer is decoupled from the host system, the global developer community can drop tailored rulesets or localized LLM evaluators into this trusted sandbox architecture to scale compliance vertically by developing other compliance agents:

* **Data anti-bias agents**: Evaluating streaming model data to flag drift or systemic bias before outputs reach consumers.
* **Data toxicity and safety agents**: Scanning in real-time to intercept harmful, illegal, or non-compliant interactions.
* **Continuous AI act alignment**: Automatically running high-risk classification audits, and producing technical documentation directly from live pipeline outputs.

### **Creating compliance-as-a-service with agents**

The era of manual, retroactive auditing is drawing to a close. Meeting compliance requirements in the agent era can be democratized by grounding agentic compliance governance in hardware-enforced TEEs and open-sourcing the orchestration primitives. 

When rooted in automation, compliance can become a business accelerator for rapid, cost-efficient deployments. Companies should be able to deploy cutting-edge agents quickly, confident that their continuous regulatory posture is faster, secured and more automated. 

You can learn more about the core mechanics of [Confidential Attested Applications here](https://developers.googleblog.com/dont-trust-verify-building-end-to-end-confidential-applications-on-google-cloud/).
