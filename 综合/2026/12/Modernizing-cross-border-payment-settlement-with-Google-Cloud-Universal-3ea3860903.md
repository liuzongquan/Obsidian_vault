---
title: "Modernizing cross-border payment settlement with Google Cloud Universal Ledger"
source: "Google Cloud Blog"
category: "综合"
score: 60
published: "2026-12-05T01:00:00+08:00"
link: "https://cloud.google.com/blog/topics/financial-services/modernizing-cross-border-payment-settlement-with-google-cloud-universal-ledger/"
tags: ["GCUL", "跨境结算", "巴林"]
---

# Modernizing cross-border payment settlement with Google Cloud Universal Ledger

巴林 BBK 银行完成与 Google Cloud Universal Ledger 的核心系统集成，试点跨境支付即时结算。

[阅读原文](https://cloud.google.com/blog/topics/financial-services/modernizing-cross-border-payment-settlement-with-google-cloud-universal-ledger/)

## 内容

As one of the Middle East’s leaders in crafting cryptocurrency policy and the first country in the region to mandate open banking, it’s natural that the Kingdom of Bahrain now has a vision of becoming an architect of next-generation payments infrastructure. That ambition is driven by strong government backing and a national digital transformation agenda. And it’s the catalyst behind the recent growth of Bahrain's fintech ecosystem growth and an acceleration of initiatives aimed at attracting significant new technology and financial services investment.

This national effort is built on top of the Kingdom’s strong regulatory framework, which is a vital mechanism in enabling the controlled testing of a wide variety of innovative financial products and services.

It’s against this backdrop that [BBK](https://www.bbkonline.com/) has established itself as a regional pioneer in digital payments. It’s also the first bank in the region to complete an integration of its core banking systems with [Google Cloud Universal Ledger](https://docs.cloud.google.com/universal-ledger) (GCUL). By demonstrating this capability in a controlled environment, BBK has developed the hands-on operational experience it needs to help shape the future of real-time, global payments.

### The challenge: unlocking cross-border liquidity

Traditionally, cross-border commercial banking has been tethered to outdated networks of middleman banks. That  payment journey often endured inefficient cut-off windows, difficult downstream reconciliation, and settlement latency that could take  days. 

To solve this, BBK teamed up with Google Cloud to pilot a digital commercial bank settlement corridor focused on intra-bank cross-border money movement between BBK’s Bahrain and Kuwait legal entities. The goal was straightforward: use GCUL to help prove that commercial bank money can settle instantly between disparate banks' systems without delays or middlemen. That in turn unlocks trapped liquidity and speeds up cross-border payments from days to seconds with 24/7/365 availability.

### Speed to value: from kickoff to pilot in four months

It’s rare for financial institutions to be excited about  projects that require interfacing with legacy cores banking platforms. But BBK believed that a well-scoped project underpinned by strong organizational alignment, clear success metrics, and GCUL’s API-first approach, could minimize the pain often caused by such efforts. One key factor was limiting the pilot to a single corridor (Bahrain to Kuwait), one payment type, and working within a single controlled environment.

Driven by a lean, cross-functional squad of BBK engineers, IT security and compliance specialists, and partners from Google Cloud and Array Innovation, BBK completed the pilot in just four months.

|  |  |  |
| --- | --- | --- |
| **Phase / sprints** | **Duration** | **Key milestones delivered** |
| Phase 1: architecture an gap analysis | Month 1 | • Scoped single corridor (Bahrain to Kuwait), single payment type, and controlled test environment with clear success metrics (reducing transactions from days to seconds).  • Mapped bank network perimeter, firewall boundaries, and information technology security controls flow. |
| Phase 2: connector deployment a core wWiring | Months 2–3 | • Handled the architectural complexity of building connectivity across two legacy cores (Bahrain and Kuwait).  • Deployed send and receive connectors inside BBK’s test environment and integrated them via APIs. |
| Phase 3: end-to-end testing and  validation | Month 4 | • Executed automated dual-signed instant and simultaneous settlement across GCUL.  • Validated daily general ledger (GL) automated reconciliation exports.  • Documented production hardening path. |

### Architecture: the power of the overlay model

It’s not necessary to replace a core banking engine to enable a next-generation ledger. By working within existing infrastructure, BBK was able to implement [overlay connector architecture](https://en.wikipedia.org/wiki/Overlay_network) for both BBK Bahrain and BBK Kuwait. This lightweight system acts as a translation bridge between existing bank APIs and the GCUL network.

![Sample BBK GCUL Architecture](https://storage.googleapis.com/gweb-cloudblog-publish/images/Sample_BBK_GCUL_Architecture_JHSsSUJ.max-1000x1000.png)

### Key architectural pillars

| **Component** | **Technical implementation** | **Why it matters for bank IT** |
| --- | --- | --- |
| Host footprint | Standard isolated machine inside the bank test environment. | No exotic hardware; fits standard virtualization and container environments. |
| Perimeter security | Zero inbound public internet access. | Operators interact exclusively via internal bank virtual desktop infrastructure so the attack surface is strictly closed. |
| Network egress | Locked down and monitored via the bank security controls to gRPC/TLS. | Connectors only communicate outbound to verified Google GCUL APIs and OAuth2 token endpoints. |
| Inter-bank transport | Mutual TLS (mTLS). | Bank-to-bank connector signaling requires cryptographically verified identities on both ends. |
| Key custody | PKCS#11 standard for on-premise HSMs. | Private keys never leave bank security boundaries, which enables compliance with central bank regulatory expectations. |

### Nuances under the hood: resilience and settlement

Integrating two separate core banking systems with a 24/7 ledger surfaces architectural nuances that traditional systems couldn’t handle natively. To address this, BBK deployed atomic transfers and native reconciliation:

* **Atomic transfer:** Multi-currency settlement is a four-step atomic process (quote and freeze, core debit, atomic dual-sign, and core credit). The transfer of the digital claim and the fulfillment of the FX leg occur simultaneously and either both sides settle in under two seconds or the entire transaction reverts.
* **Native reconciliation:** To ensure seamless continuity with standard accounting operations, the solution automatically generates daily end-of-day GL reconciliation exports in familiar formats, which ensures full auditability.

### Navigating complexity: security and compliance

For BKK, prioritizing security and compliance was paramount throughout the pilot. The bank’s solution needed to be well-received in a heavily regulated space and that meant navigating an environment with evolving regulations for tokenized deposits.

From the onset, BBK developed this initiative in a controlled pilot environment with a mindset of "security as an enabler for innovation." By involving technology security, cybersecurity, and GRC specialists from day one, BBK seamlessly implemented key regulatory and security, and governance requirements that covered system hardening, data protection, third-party risk management, and cybersecurity governance throughout the design stage and into the project's foundation.

### Looking forward: the path to live settlement

The pilot’s most important accomplishment was cutting settlement times from days to seconds, even with 24/7 operation, all without replacing BBK’s existing core infrastructure.

Having proven the concept between two legal entities, there’s real enthusiasm for expanding to additional entities, exploring tokenized assets, and introducing programmable payments. Now, BBK is focusing on working with regulators to clearly articulate how this approach can be used, securing approvals, scaling the solution, and hardening security.

Mona Al-Sayed, general manager for operations at BBK, praised the potential for systems like GCUL: "The proof of concept has given us evidence that this is no longer theory. Banks can have 24/7 instant, atomic reconciliation. GCUL can connect core systems, and now we can decide how to scale from here."
