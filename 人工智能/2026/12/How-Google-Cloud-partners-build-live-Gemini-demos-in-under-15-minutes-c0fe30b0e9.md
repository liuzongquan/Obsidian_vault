---
title: "How Google Cloud partners build live Gemini demos in under 15 minutes"
source: "Google Cloud Blog"
category: "人工智能"
score: 70
published: "2026-12-03T01:00:00+08:00"
link: "https://cloud.google.com/blog/topics/partners/how-google-cloud-partners-cut-demo-prep-to-minutes/"
tags: ["Gemini Enterprise", "demo生成器", "合作伙伴"]
---

# How Google Cloud partners build live Gemini demos in under 15 minutes

谷歌云开源Gemini演示生成器，合作伙伴将演示环境搭建时间从数天压缩到15分钟内。

[阅读原文](https://cloud.google.com/blog/topics/partners/how-google-cloud-partners-cut-demo-prep-to-minutes/)

## 内容

Technology evaluations are changing. With the speed at which AI can deliver working prototypes, sellers that demonstrate real results to customers earlier in the sales cycle have an advantage. The open-source [demo generator for Gemini](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/search/gemini-enterprise/ge-demo-generator) helps our partners deliver this, automating custom Google Cloud demo builds end to end in minutes. 

### How partners are putting the demo generator for Gemini to work

Google Cloud partners are already using the demo generator to accelerate proof of value and move customer conversations forward. By bringing live, tailored environments into the first meeting, **CDW, Devoteam, Tridorian, Netpremacy, and Intuitive.AI** are saving valuable time, uncovering high-value use cases, and building immediate momentum toward pilot adoption.

Here’s what those five partners are seeing across their presales practices:

|  |  |  |
| --- | --- | --- |
| **Partner** | **Setup time reduction** | **Primary business outcome** |
| **CDW** | From 1–2 weeks to 13–15 minutes | Solutions architects bring live, sector-specific agents into first discovery calls |
| **Devoteam** | From multi-day workstreams to 20 minutes | Bypasses proof-of-concept (POC) friction to accelerate and activate customers |
| **Intuitive.AI** | On-demand environment generation | Tailors live agents to chief revenue officer (CRO), chief medical officer, and chief compliance officer priorities |
| **Netpremacy** | Deployed the tool to their team in one hour, demos available now in 15 minutes | Rapidly demonstrates multi-agent workflows with interactive UI cards and A2A functionality |
| **Tridorian** | From 3–5 hours to under 15 minutes | Compresses customer evaluations into five-day proof-of-value sprints |

For a partner business, time savings help change the economics of presales. Senior architects spend less time staging demo infrastructure and more time working with customers on production architectures. Instead of just presenting technical features, sales teams can now deliver solutions that directly address the high-value capabilities business owners care about. When a live environment shows up early in the sales cycle, teams can move straight from technical discovery into scoping real deployments — as Tridorian does with its five-day proof-of-value sprints.

#### CDW: Repeatable discovery with their Gemini Foundry

By integrating the generator into its presales practice, CDW created its internal Gemini Foundry for repeatable discovery demos. Instead of waiting for late-stage technical reviews, CDW solutions architects now bring working, data-backed Gemini agents tailored to a customer’s industry into the initial discovery meeting.

#### Devoteam: The power of ready

Devoteam rolled out localized demo capabilities across multiple languages for its sales and technical teams.

"Strategy without execution is just the noise before a missed opportunity. The Gemini Demo Generator bridges that gap entirely. It allows our sales and technical teams to enter any customer discussion already victorious. By putting highly contextualized AI capabilities in their hands in 20 minutes, we help them bypass the typical proof-of-concept friction and realize immediate business value. This is how we out-maneuver the competition and lead the market."  
— **Jason Quek**, Global Chief Technology Officer, Devoteam

#### Intuitive.AI: Role-specific executive workflows

Intuitive.AI uses the generator’s synthetic data capabilities to mirror the operational metrics executive buyers care about across regulated industries.

"Line-of-business leaders across industries respond to specificity. Our agents demonstrate workflows that matter to their top and bottom line: a manufacturing CRO sees demand forecasting impact on revenue; a healthcare chief medical officer sees clinical documentation automation; a financial services chief compliance officer sees transaction-monitoring agents in real-time action. When executives see their exact operational challenge reflected in a live agent and not a generic walkthrough, the conversation shifts from 'is this possible?' to 'when can we deploy?'"  
— **Natallia Beliakova**, Chief Alliances and Marketing Officer, Intuitive.AI

#### Netpremacy: Curated vertical demos at speed

Netpremacy built curated vertical demos for its enterprise accounts using the Agent Development Kit (ADK), Agent2Agent (A2A) protocol, and A2UI components.

"The demo generator has been an exceptional addition to our toolkit at Netpremacy. Within an hour of deployment, we were able to build well-curated, fully functioning, sector-specific demos. It is incredibly impressive to see such rapid ADK implementations leveraging A2A and A2UI renderings with integrated chip cards. This tool will significantly accelerate how we showcase practical business value to our clients."  
— **Guy Ellis**, Professional Services Director, Netpremacy Global Services

#### Tridorian: Turning presales into validation

For Tridorian, automating custom demo scripting for enterprise evaluations shortened the path from first meeting to customer proof of value.

"Before the demo generator, building bespoke, data-grounded agentic demos took our pre-sales engineering teams three to five hours of manual scripting. Automated provisioning compressed that setup to under 15 minutes. Putting live, customer-tailored environments in front of leadership on day one cuts evaluation cycles down to rapid five-day Proof-of-Value sprints. It turns pre-sales into an immediate validation engine."  
— **Jimmy Jigmo**, Founder and CEO, Tridorian

### How it works

Built with Gemini on Google Cloud, the open-source demo generator is a best-effort sample that handles the heavy lifting of presales setup end to end. Partners can plug in their own industry templates, customize domain prompts, and set governance guardrails.

Here’s what it does for your team behind the scenes:

* **Instant homework on your customer:** Automatically analyzes a prospect’s company profile and target executive roles (such as CFOs, CROs, and operations leaders) to generate realistic industry scenarios and matching synthetic data on the fly.
* **A working sandbox in minutes:** Instead of flat slide decks, it creates a script that enables you to spin up a working Google Cloud environment — connecting BigQuery datasets, Firestore databases, live backend APIs, and multi-agent workflows with an interactive UI that stakeholders can test in real time.
* **Worry-free cost control:** Runs automated teardown scripts after customer meetings to remove temporary cloud resources and help keep your demo budgets predictable.

### From first meeting to deployment

Across industries, the partners winning AI business are the ones quickly moving customer conversations from discovery into real production work. As Intuitive.AI’s Natallia Beliakova put it, showing a live agent built around a buyer’s exact operational problem shifts the conversation from "is this possible?" to "when can we deploy?" When presales teams spend less time building demo infrastructure, they can spend more time delivering that outcome alongside customers.

* **For solutions architects and presales engineers:** Deploy the open-source [demo generator for Gemini on GitHub](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/search/gemini-enterprise/ge-demo-generator) in your Google Cloud environment and build a live sandbox for your next customer discovery call.
* **For partner sales and practice leaders:** Share the repository with a lead architect to pilot a vertical template for your top target industry, and visit [Google Cloud AI partners](https://cloud.google.com/partners/ai) for reference architectures, partner solutions, and go-to-market resources.
