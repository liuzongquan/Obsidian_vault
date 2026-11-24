---
title: "How open will the IVO industry be?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-11-25T04:02:44+08:00"
link: "https://www.lesswrong.com/posts/mqf2NXFTHZeD5apXx/how-open-will-the-ivo-industry-be"
tags: ["IVO", "AI监管", "审计行业"]
---

# How open will the IVO industry be?

文章类比金融审计行业集中度，分析独立验证组织（IVO）这一AI监管路径的市场结构。

[阅读原文](https://www.lesswrong.com/posts/mqf2NXFTHZeD5apXx/how-open-will-the-ivo-industry-be)

## 内容

The usual reference classes that are brought up for AI Safety are Nuclear & Aviation, but the **financial auditing industry** may be a closer match.[[1]](https://www.lesswrong.com/posts/mqf2NXFTHZeD5apXx/how-open-will-the-ivo-industry-be#fnfkw65ngzar8) The closest match to Independent Verification Organizations (IVOs), the leading approach in AI regulation, are auditors registered with the Public Company Accounting Oversight Board (PCAOB).

As of March 2026, 230 auditing firms served 6,286 SEC registrants, but just **four firms audited approximately 90% of large accelerated filers**. The financial auditing industry is relatively competitive when serving small companies but highly concentrated when serving large companies. Will the IVO industry be similar, with only a few firms doing most of the internal auditing work at frontier labs?

There are a lot of factors pushing towards consolidation:

* **Trust & access:** It requires a lot of trust for a frontier lab to give an external organization access to its internal operations, particularly given the commercial and security sensitivity of the information involved. Government designation of IVOs may lower this barrier somewhat, but I expect established relationships and reputations to remain significant competitive advantages.
* **Concentration of demand:** There are currently only ~4 frontier labs. This limits the number of IVOs that the market can sustain, particularly if each lab only contracts with one or two IVOs. To the degree that we succeed at pacing the frontier, however, I expect this to give lagging developers a chance to catch up and increase the number of frontier labs.
* **Barriers to entry:** Government regulation tends to introduce fixed costs associated with accreditation, compliance, documentation and legal liability. These costs disproportionately burden smaller organizations and give established firms a competitive advantage.
* **Economies of scale:** Much of the infrastructure, technical expertise and evaluation tooling required to audit a frontier lab can presumably be reused across clients, making larger IVOs more cost-efficient.
* **Financial independence:** An IVO with a diversified client base is less financially dependent on any individual lab, potentially making it easier to maintain independence and credibility with regulators.

The main counterpoint is **technical specialization**. There is simply a huge number of ways that AI can go wrong, more than in any other reference class, although the financial sector comes closer, with risks including fraud, mismanagement, cyberattacks, systemic instability and more. Finance deals with this partly through a large number of overlapping regulatory agencies with distinct jurisdictions. In AI, we may instead see IVOs specializing in different risk domains. For example, Fathom's [Recommendations for Implementing IVOs Pursuant to EO N-9-26](https://fathom.org/insights/recommendations-for-implementing-ivos-pursuant-to-eo-n-9-26) explicitly recommend designating IVOs by risk domain and allowing them to subcontract to specialist organizations.

| Risk domain | What an IVO would assess | Potential existing specialists |
| --- | --- | --- |
| **Biosecurity** | AI-enabled biological threats and effectiveness of safeguards | SecureBio, Gryphon Scientific |
| **Cybersecurity** | Offensive cyber capabilities, critical infrastructure risks and safeguards | Irregular, Gray Swan |
| **Loss of control** | Scheming, deception, autonomous replication, containment and shutdown reliability | Redwood Research, Apollo Research, FAR.AI |
| **Recursive self-improvement (RSI)** | Automation of AI R&D, capability acceleration and internal model deployment | METR |
| **Child Safety** | Exposure to harmful content, encouragement of self-harm, sexual exploitation, emotional dependency, manipulative behavior and effectiveness of age-appropriate safeguards | Common Sense Media, Humane Intelligence, Thorn |

If there is no technical specialization, I expect most of the auditing work to be done by ~4 large IVOs, with an ecosystem of smaller IVOs working with non-frontier labs or specializing in occasional ultra-specific needs.

If there is technical specialization among IVOs, that may increase the diversity of the ecosystem, but at the cost of making the entire regulatory landscape more homogeneous, since it will be easier for the same org to get multiple IVO certificates than it would be for them to work across government programs.

1. **[^](https://www.lesswrong.com/posts/mqf2NXFTHZeD5apXx/how-open-will-the-ivo-industry-be#fnreffkw65ngzar8)**

   The risks posed by banks are also structurally more similar to those posed by AI than to those posed by nuclear power plants or planes. Both banks & AI provide a service that tends to wind itself deeply into every other industry, are subject to intense specification gaming, and pose larger systemic risks if not taken seriously (obvious disanalogies are obvious).

  
  
[Discuss](https://www.lesswrong.com/posts/mqf2NXFTHZeD5apXx/how-open-will-the-ivo-industry-be#comments)
