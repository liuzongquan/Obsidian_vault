---
title: "Add a knowledge and context layer to Gemini with the Neo4j Agent"
source: "Google Cloud Blog"
category: "人工智能"
score: 76
published: "2026-12-05T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/"
tags: ["Neo4j Agent", "Gemini", "知识图谱"]
---

# Add a knowledge and context layer to Gemini with the Neo4j Agent

Google Cloud 介绍通过 Neo4j Agent 为 Gemini 增加知识图谱上下文层，提升多智能体跨系统问答准确性。

[阅读原文](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/)

## 内容

With [Gemini](https://cloud.google.com/ai), you can bring third-party agents from leading enterprise applications into one place and use them together to answer complex questions. But those agents don't know how the entities in one system relate to the entities in another. In this post, we show how adding the Neo4j Agent gives Gemini a knowledge and context layer: a graph of your accounts, people and systems that helps multi-agent workflows resolve cross-system questions accurately.

The Google Cloud Marketplace lists many [AI Agents as a Service](https://console.cloud.google.com/marketplace/browse?filter=solution-type:ai-agent-service). A number of these agents interface with packaged applications, including:

* [Salesforce Sales Cloud](https://console.cloud.google.com/marketplace/product/agentforce-sales-experience-p/agentforce-sales-agent)
* [Sana from Workday](https://console.cloud.google.com/marketplace/product/wd-gps-gcpmp-prod/sana-from-workday)
* [Adobe Marketing Agent](https://console.cloud.google.com/marketplace/product/adbe-gcp0739/ama-gemini)
* [ServiceNow Now Assist for IT Operations Management](https://console.cloud.google.com/marketplace/product/now-80cc7417af/now-assist-for-itom)
* [Manhattan Associates Warehouse Labor](https://console.cloud.google.com/marketplace/product/manhattan-gcm-public/)

These applications specialize in their own domains. For instance, Salesforce Sales Cloud is excellent at bringing deep CRM expertise and managing sales cycles while Sana Workday is great for managing HR and finance. Many business functions cross domains. A new salesperson might need to be provisioned from within Workday. That would then flow to Salesforce, where the accounts managed by that salesperson would be assigned. Gemini can orchestrate multiple agents interacting across platforms.

Gemini is great at converting natural language into agent requests. However, it lacks the knowledge and context to understand the relationships between systems and the entities within them. Knowledge graphs and context graphs are approaches to representing that information. An agent containing knowledge and context can be used in conjunction with other platform agents to create agentic flows that reason intelligently across systems.

### Knowledge and context

Adding a knowledge graph and context layer such as the one provided by the Neo4j Agent is necessary for the following reasons:

* **Understanding relationships:** It enables the AI to grasp the connections and context between disparate systems and their entities.
* **Intelligent reasoning:** It facilitates agentic flows where an agent can reason intelligently across multiple systems.
* **Orchestration:** It lets Gemini coordinate multiple third-party agents, allowing them to interact across platforms to solve complex, cross-domain problems.

Neo4j is a graph database well-suited to representing knowledge and context graphs. This pattern has emerged in the broader industry and led to the adoption of a context and knowledge layer in AI systems.

The [Neo4j Agent available in Google Cloud Marketplace](https://console.cloud.google.com/marketplace/product/neo4j-mp-public/neo4j-agent) integrates tightly with Gemini. By installing that agent in a Gemini instance alongside other agents, requests can be made to the system that work across agents.

Historically, a primary barrier to graph adoption was the manual overhead of designing ontologies and executing complex data migrations. Today, the combination of Gemini's natural language understanding and the Neo4j Agent makes it easier to extract entities across enterprise systems and automatically populate a living knowledge graph. 

However, creation is only the first step of the lifecycle. Once established, this graph becomes a shared context layer. At runtime, Gemini can query this pre-grounded relationship topology first resolving cross-domain dependencies across customer accounts, organizational structures and IT entitlements to orchestrate multi-agent execution with high fidelity and minimal context bloat.

The resulting architecture is shown below.

![1 - arch](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_-_arch.max-1000x1000.png)

Neo4j as a Knowledge and Context Layer in Gemini

Once subscribed to the Neo4j Agent, it is available within Gemini. The same process can be followed to subscribe to other agents. That then results in a Gemini instance with multiple agents available.

![2 - ge](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_-_ge.max-1000x1000.png)

Gemini with Multiple Agents

### An example using multiple agents

So, we might query Gemini, using the Agentforce agent, asking a question such as: “Return a list of accounts including sales regions and sub-regions. Give the account owner for each.”

![3 - ge](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_-_ge.max-1000x1000.png)

We can then pass the result to the Neo4j agent, with a prompt like: “Convert the information provided by the Agentforce agent to a knowledge graph showing the hierarchy of regions and accounts.”

![4 - ge](https://storage.googleapis.com/gweb-cloudblog-publish/images/4_-_ge.max-1000x1000.png)

In complex enterprise environments, coordinating multiple domain-specific agents within a single workflow requires a unified context layer. By leveraging modern agentic protocols like [Google's Agentic Resource Discovery (ARD)](https://developers.googleblog.com/announcing-the-agentic-resource-discovery-specification/) alongside a Neo4j knowledge graph, Gemini can dynamically identify available agents, resolve cross-system relationships and coordinate multi-agent workflows.

![5 - ge](https://storage.googleapis.com/gweb-cloudblog-publish/images/5_-_ge.max-1000x1000.png)

![6 - ge](https://storage.googleapis.com/gweb-cloudblog-publish/images/6_-_ge.max-1000x1000.png)

![7 - neo4j](https://storage.googleapis.com/gweb-cloudblog-publish/images/7_-_neo4j.max-1000x1000.png)

The result is a graph showing our sales organization and assigned accounts. This can be overlaid against the representation of the reporting structure for these salespeople within Workday. Gemini can then flag discrepancies in account mappings and org structure. A user can work in an iterative loop with the AI to resolve those issues.

### Driving efficiency

Graph-grounded architectures improve efficiency by retrieving only relevant subgraphs instead of feeding raw database schemas or large documents into models. This reduces context token overhead by over 70%, lowers inference costs by up to 4x and slashes latency in multi-turn flows.

A recent [NICD and Neo4j study](https://arxiv.org/pdf/2606.05901) also showed that grounding agentic flows with knowledge graphs halves hallucinated responses and doubles task success rates, eliminating wasteful retries.

This is one example of how agents can interact with each other within Gemini, reasoning across multiple systems. Many more are possible. If you’re using Gemini today with third-party agents through the Google Cloud Marketplace, this approach may be useful to you. 

---

Acknowledgements: Special thanks to Nithin Reddy Cheruku, Principal Applied AI Architect at Google Cloud, for contributing the multi-agent ARD orchestration architecture and driving efficiency, research synthesis and technical validation for this post.
