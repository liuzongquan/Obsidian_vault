---
title: "Cloud CISO Perspectives: Security Summit 2026: A CISO's guide to machine-speed defense"
source: "Google Cloud Blog"
category: "综合"
score: 70
published: "2026-12-01T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-security-summit-ciso-guide-machine-speed-defense/"
tags: ["Google CISO", "机器速度防御", "Agent安全"]
---

# Cloud CISO Perspectives: Security Summit 2026: A CISO's guide to machine-speed defense

Google 威胁情报 VP 撰文，建议 CISO 以机器速度防御应对自主 Agent 带来的威胁格局变化。

[阅读原文](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-security-summit-ciso-guide-machine-speed-defense/)

## 内容

Welcome to the second Cloud CISO Perspectives for November 2026. Today, Sandra Joyce highlights CISO guidance from our Security Summit earlier this month.

As with all Cloud CISO Perspectives, the contents of this newsletter are posted to the [Google Cloud blog](https://cloud.google.com/blog/products/identity-security/). If you’re reading this on the website and you’d like to receive the email version, you can [subscribe here](https://cloud.google.com/resources/google-cloud-ciso-newsletter-signup).

aside\_block
:   <ListValue: [StructValue([('title', 'Get vital board insights with Google Cloud'), ('body', <wagtail.rich\_text.RichText object at 0x7fa6253d2850>), ('btn\_text', 'Visit the hub'), ('href', 'https://cloud.google.com/solutions/security/board-of-directors?utm\_source=cgc-site&utm\_medium=et&utm\_campaign=FY26-Q2-GLOBAL-GCP39634-email-dl-dgcsm-CISOP-NL-177159&utm\_content=-&utm\_term=-'), ('image', None)])]>

### **Security Summit 2026: A CISO's guide to machine-speed defense**

By Sandra Joyce, VP, Google Threat Intelligence

![Sandra Joyce](https://storage.googleapis.com/gweb-cloudblog-publish/images/2022_S_Joyce_Headshot.max-1000x1000.jpg)

Sandra Joyce, VP, Google Threat Intelligence

Autonomous agents and large language models have fundamentally transformed how software is built, how applications run, and how enterprise workflows operate. At Google, we’re seeing these innovations unlock unprecedented developer velocity and operational scale. They’re also triggering a profound shift in the global threat landscape that’s forcing CISOs to reconsider how they do business and assess risk.

As security leaders, CISOs must balance mitigating complex enterprise risks while enabling innovation and development speed. Doing nothing — or attempting to apply traditional, static security frameworks to dynamic, autonomous systems — will lead to a surge in security incidents and unmanageable alert fatigue.

Adversaries are rapidly adapting to the agentic era, driving major structural shifts in how software is built, expanding attack surfaces, and using automation to build highly autonomous, multi-agent exploitation frameworks capable of executing attack campaigns. At our [Security Summit earlier this month](https://cloudonair.withgoogle.com/events/summit-amer-security-2026), we shared our newest advancements on how we are helping organizations build securely, secure their enterprise systems, and defend at machine speed.

[The New Era of Cloud Security: Google Cloud Security & Wiz in Action](https://youtube.com/watch?v=eZUbPRXOJoo)

#### The New Era of Cloud Security: Google Cloud Security & Wiz in Action

Building a resilient posture in the agentic era demands proactive disruption at the source. CISOs should encourage their organizations to take three key proactive steps:

1. Shift security left into the developer's coding environment while connecting findings to runtime reachability.
2. Replace flat-trust architectures with dynamic governance and continuous visibility across all autonomous agent permissions.
3. Modernize SOC capabilities with autonomous, intelligence-driven operations capable of responding at machine speed.

**Build securely in the agentic era**

To address the risks associated with AI-accelerated development, organizations must transition from manual security gates to a born-secure development pipeline. Threat actors like [UNC6780 are actively targeting](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai?e=48754) autonomous tools and open-source development practices.

"Security controls need to function natively inside developer workflows, acting as a real-time spellcheck for cybersecurity to catch toxic prompts and poisoned packages instantly."

Instead of attacking human developers directly, they hijack LLM toolkits, execute prompt injections, and embed toxic prompts designed to [blind automated security scanners](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-our-security-forecast-2027). Traditional security controls struggle here with fragmented visibility across the software development lifecycle:

* The coding environment understands developer intent and code syntax but lacks visibility into cloud permissions.
* The CI/CD pipeline inspects application packages but lacks runtime reachability context.
* The production cloud sees live attacks but can’t directly remediate source code flaws.

Security controls need to function natively inside developer workflows, acting as a real-time [spellcheck for cybersecurity](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-how-google-monitors-ai-threats-advances-ai-defenses) to catch toxic prompts and poisoned packages instantly. Because no single model can identify every flaw, Google Cloud employs a multi-model orchestration approach that combines Gemini with open-source and commercial models to cross-validate findings, strip out false positives, and uncover complex logic flaws.

Crucially, flaw discovery must be linked directly to automated remediation. Tools like [CodeMender](https://cloud.google.com/blog/products/identity-security/how-to-run-codemender-in-your-pull-requests) can autonomously write, test, and submit verified pull requests for discovered vulnerabilities, transforming months-long remediation backlogs into machine-speed triage.

**Secure enterprise systems and workloads**

Securing the codebase is only half the battle. Once models and agents reach production, CISOs face infrastructure and runtime threats, especially from emerging threat vectors such as [LLMJacking](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models), [espionage and intellectual property theft](https://cloud.google.com/blog/topics/threat-intelligence/prc-targets-us-medical-research), and [cybercrime extortion](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold/).

Granting autonomous agents broad, flat internal permissions can create dangerous, single points of failure. If an attacker compromises a single credential or legitimate tool, flat trust allows lateral movement and unauthorized autonomous actions across the enterprise.

It’s vital that we break flat-trust architectures. The unified security graph can help eliminate blind spots by connecting code repositories, model weights, data lineage, and runtime identities into a single living map. By using the [Wiz Security Graph](https://www.wiz.io/lp/wiz-security-graph) alongside [Google AI Threat Defense](https://cloud.google.com/transform/securing-enterprise-agility-in-the-machine-speed-era), organizations gain contextual risk prioritization to sever toxic attack paths before adversaries can exploit them.

**Defend at machine speed**

When threat actors operate with autonomous tools, human-led manual response times are no longer viable. 

GTIG and Mandiant have observed multiple threat actors [abusing the open-source, agentic pentesting frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) ARTEX, Hexstrike, and CAIRN in incident response engagements to conduct a broad range of actions across multiple phases of the attack lifecycle. This represents a paradigm shift towards intrusions occurring at machine speed, with the automated chaining of complex attack paths scaling intrusions exponentially.

Meanwhile, advanced threat actors like [SANDWORM RELIC](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai) have integrated generative models directly into their targeting pipelines to automate reconnaissance, rapidly generate tailored phishing lures, and craft novel code obfuscation techniques in ongoing campaigns.

Defending against machine-speed threats requires shifting to autonomous investigation backed by strategic human oversight. By fusing deep frontline threat intelligence directly into runtime security models, Google Security Operations can deliver continuous detection across multicloud environments, enabling automated threat hunts and sub-second log parsing across petabytes of telemetry.

By embedding security natively into the development pipeline and uniting runtime context with autonomous defense, CISOs can confidently empower their organizations to build boldly and securely in the agentic era. To see how we are putting these principles into practice, explore our [Security Summit 2026 sessions on demand now](https://cloudonair.withgoogle.com/events/summit-amer-security-2026).

aside\_block
:   <ListValue: [StructValue([('title', 'Join the Google Cloud CISO Community'), ('body', <wagtail.rich\_text.RichText object at 0x7fa61fc16610>), ('btn\_text', 'Learn more'), ('href', 'https://rsvp.withgoogle.com/events/google-cloud-ciso-community-interest-form-2026?utm\_source=cgc-blog&utm\_medium=blog&utm\_campaign=FY25-Q1-global-GCP30328-physicalevent-er-dgcsm-parent-CISO-community-2025&utm\_content=cisop\_&utm\_term=-'), ('image', None)])]>

### **In case you missed it**

Here are the latest updates, products, services, and resources from our security teams so far this month: 

* **How Google Does It: Using agents to help find, track, and fix vulnerabilities**: Threat actors can now find software flaws faster than ever. To maintain an agile, responsive defense, we now use agentic systems with existing foundations. [**Read more**](https://cloud.google.com/transform/how-google-does-it-using-agents-help-find-track-and-fix-vulnerabilities).
* **How to run CodeMender in your pull requests**: CodeMender brings automated code fixes directly into developer workflows. Here’s a reference architecture that wires it directly into Git pull requests. [**Read more**](https://cloud.google.com/blog/products/identity-security/how-to-run-codemender-in-your-pull-requests).
* **Google is named a Leader in the 2026 Gartner Magic Quadrant for SIEM**: We are proud to announce that Gartner has recognized Google as a Leader in the 2026 Gartner Magic Quadrant for Security Information and Event Management (SIEM). [**Read more**](https://cloud.google.com/blog/products/identity-security/google-is-named-a-leader-in-the-2026-gartner-magic-quadrant-for-siem).
* **Sovereign AI on your terms, made with Europe**: At the Sovereign AI Summit in Brussels, we announced new Sovereign Cloud from Google solutions to give you more control over your AI stack. [**Read more**](https://cloud.google.com/blog/products/identity-security/sovereign-ai-on-your-terms-made-with-europe).
* **Sovereign AI on your terms: Our new startup accelerator is open**: We’re announcing an open call for applications for the Google for Startups Accelerator: Sovereign AI, available in Europe and Israel. [**Read more**](https://cloud.google.com/blog/topics/startups/sovereign-ai-on-your-terms-our-new-startup-accelerator-is-open).
* **Inside the new Data Boundary experience**: Discover the new Google Cloud Data Boundary experience, combining automated compliance, regional data residency, and AI-assisted governance. [**Read more**](https://cloud.google.com/blog/products/identity-security/inside-the-new-data-boundary-experience).
* **How ISVs are unlocking European workloads on Google Cloud Dedicated**: Learn how ISVs empower European enterprises to run critical workloads on Google Cloud Dedicated under local operational custody. [**Read more**](https://cloud.google.com/blog/products/identity-security/how-isvs-are-unlocking-european-workloads-on-google-cloud-dedicated).
* **How Spanner Graph detects Google Ads fraud and abuse**: Learn how the Google Ads team uses Spanner Graph to uncover connections between malicious assets before they can harm users or advertisers. [**Read more**](https://cloud.google.com/blog/products/databases/how-spanner-graph-detects-google-ads-fraud-and-abuse).
* **How to simplify cloud access with Unified Access Policies (in preview)**: Google Cloud's next-generation access control engine in Cloud IAM consolidates allow and deny rules into one unified schema. [**Read more**](https://cloud.google.com/blog/products/identity-security/how-to-simplify-cloud-access-with-unified-access-policies).
* **Autonomous defense at cloud speed with SentinelOne and Google Security Operations**: Google Cloud and SentinelOne have joined forces to solve the threat scaling challenge with a fundamentally re-architected integration. [**Read more**](https://cloud.google.com/blog/topics/partners/autonomous-defense-at-cloud-speed-with-sentinelone-and-google-security-operations).
* **AI-powered cloud governance: What's new in Organization Policy**: Organization Policy Model Context Protocol (MCP) server is now generally available. Here’s how that can help you secure your agents. [**Read more**](https://cloud.google.com/blog/products/identity-security/ai-powered-cloud-governance-whats-new-in-organization-policy).

Please visit the Google Cloud blog for more security stories [published this month](https://cloud.google.com/blog/products/identity-security).

aside\_block
:   <ListValue: [StructValue([('title', 'Learn something new'), ('body', <wagtail.rich\_text.RichText object at 0x7fa61fc15090>), ('btn\_text', 'Watch now'), ('href', 'https://www.youtube.com/watch?v=BtvVsGDTkYI'), ('image', None)])]>

### **Threat Intelligence news**

* **GTIG AI Threat Tracker: Agentic threat activity crosses a significant threshold**: Google Threat Intelligence Group (GTIG) and Mandiant examine how adversaries across the cybercrime, espionage, and information operations spectrum are operationalizing automation to compress attack timelines, scale operations, and execute multi-stage intrusions at machine speed. [**Read more**](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold).
* **COLD RELIC, a case study in impersonation and compromise**: Recent Mandiant incident response investigations have uncovered critical new insights into COLD RELIC’s social engineering and post-compromise tradecraft. We are sharing this end-to-end analysis, along with actionable detection and hardening guidance, to help organizations defend against their ongoing use of stolen pretexts, localized residential proxies, and cross-cloud identity abuse. [**Read more**](https://cloud.google.com/blog/topics/threat-intelligence/cold-relic-a-case-study-in-impersonation-and-compromise).
* **ARMORY CASTLE exploits vSphere**: ARMORY CASTLE’s use of BONESAW represents significant new insight into this threat actor’s post-exploitation tactics. Here’s our analysis, along with mitigation and hardening guidance, to support defenders in detecting this threat. [**Read more**](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere).
* **The rise of LLMJacking: How threat actors monetize compromised resources**: Mandiant responded to multiple incidents in 2026 in which threat actors hijacked enterprise access to large language models, a tactic known as LLMJacking that can generate large spikes in fraudulent cloud charges in a matter of hours. [**Read more**](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models).

Please visit the Google Cloud blog for more threat intelligence stories [published this month](https://cloud.google.com/blog/topics/threat-intelligence/).

### **Now hear this: Podcasts from Google Cloud**

* **Navigating agent swarms and machine-speed defense**: Chris Betz, CISO, Google Cloud, discusses on the **Cloud Security Podcast** why CISOs must move past manual code gates and slow change committees to adopt automated industrial-scale controls and routine software freshness. [**Listen here**](https://www.youtube.com/watch?v=54a7gszen6c).
* **The new frontline of supply chain attacks**: Ben Read, head of strategic threat intelligence, Wiz, joins the **Defender’s Advantage podcast** to explore the rapidly-shifting landscape of software supply chain compromises. [**Listen here**](https://www.youtube.com/watch?v=UZTDI21814E&list=PLjiTz6DAEpuINUjE8zp5bAFAKtyGJvnew&index=3).
* **From prompting to autonomy, the evolution of adversarial AI**: Aurora Blum and Kelli Vanderlee, authors of our AI Threat Tracker report, join the **Defender’s Advantage podcast** to discuss their latest observations. They note the shift to more agentic uses, as threat actors evolve being individual prompting, the rise of LLMjacking, and supply chain attacks that have impacted internal AI infrastructure and resources for enterprises. [**Listen here**](https://www.youtube.com/watch?v=FsJojyouDwg&list=PLjiTz6DAEpuINUjE8zp5bAFAKtyGJvnew&index=2).
* **ARTEX and friends: Enter agentic offensive frameworks**: Aurora Blum and Rohit Nambiar, Google Threat Intelligence Group, join the **Defender’s Advantage podcast** to detail their research into agentic pentesting frameworks such as ARTEX. [**Listen here**](https://www.youtube.com/watch?v=VBzMIdKvVWQ&list=PLjiTz6DAEpuINUjE8zp5bAFAKtyGJvnew&index=1).

To have our Cloud CISO Perspectives post delivered twice a month to your inbox, [sign up for our newsletter](https://cloud.google.com/resources/google-cloud-ciso-newsletter-signup). We’ll be back in a few weeks with more security-related updates from Google Cloud.
