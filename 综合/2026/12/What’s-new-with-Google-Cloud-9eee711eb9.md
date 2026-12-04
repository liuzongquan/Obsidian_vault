---
title: "What’s new with Google Cloud"
source: "Google Cloud Blog"
category: "综合"
score: 65
published: "2026-12-05T01:00:00+08:00"
link: "https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud/"
tags: ["Gemini", "动态路由", "Google Cloud"]
---

# What’s new with Google Cloud

Google Cloud周度更新汇总，含Gemini平台动态LLM路由降低推理成本、Drupal安全加固等条目。

[阅读原文](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud/)

## 内容

Want to know the latest from Google Cloud? Find it here in one handy location. Check back regularly for our newest updates, announcements, resources, events, learning opportunities, and more.

---

**Tip**: Not sure where to find what you’re looking for on the Google Cloud blog? Start here: [Google Cloud blog 101: Full list of topics, links, and resources](https://cloud.google.com/blog/topics/inside-google-cloud/complete-list-google-cloud-blog-links-2021).

---

aside\_block
:   <ListValue: []>

### Nov 30 - Dec 4

* **Dynamic LLM Routing on Gemini platform: Cut Inference Costs Without Retraining**Route prompts dynamically across models on Gemini platform to lower inference costs—without training a classifier or redeploying containers. Sending simpler requests to lighter models and harder tasks to larger models helps reduce spend while preserving output quality.  
    
  [Read the blog post on Google Cloud Community](https://discuss.google.dev/t/dynamic-llm-routing-on-vertex-ai-cut-inference-costs-without-training-a-classifier-or-redeploying-containers/416482)
* **Hardening your external developer portal: Best practices and a deep dive on Drupal security**As AI accelerates vulnerability discovery and remediation, external Drupal developer portals face heightened security demands alongside classic CMS risks. Join Dezső Biczó, Ákos Horváth, and Kristof Van Tomme from Pronovix on Wednesday, December 16, 2026, at 5:00 PM CET (11:00 AM EST) for a Community TechTalk covering architectural failure points across Drupal, identity providers, and Apigee, practical hardening steps, and considerations for evolving AI and agentic ecosystems.  
    
  [Register for the December 16 Community TechTalk](https://goo.gle/acttsessions)
* **Deploy Dataflow streaming job updates without manual orchestration**Updating a Dataflow streaming job with incompatible changes used to mean stopping and replacing the pipeline by hand, or running two pipelines and managing the cutover yourself. This guide shows how to do both declaratively with Automated Stop and Replace and Automated Parallel Pipeline Updates, with launch options for the SDKs, gcloud, Terraform, and Config Connector.  
    
  [Read the guide](https://medium.com/@bhisevishal/declarative-deployments-for-google-cloud-dataflow-streaming-jobs-b7ca7187e6a0)
* Static API keys break per-user permissions and audit trails once Model Context Protocol (MCP) servers move from local stdio to HTTPS. This guide compares five OAuth 2.0 flows, shows why pre-registered 3-legged OAuth with PKCE fits corporate identity providers, and deploys a runnable Python server on Cloud Run wired into Gemini with RFC 9728 discovery and JWKS verification.  
    
  [Read the full guide](https://discuss.google.dev/t/how-to-secure-remote-mcp-servers-on-cloud-run-with-oauth-2-0-pkce/419309)

### Nov 23 - Nov 27

* **Manage AI costs and privacy in Apigee**Scaling AI workflows across teams can create surprise costs, privacy gaps, and scattered controls. In a recent post, Luis Cuellar explains how Apigee helps teams manage AI traffic with smart model routing, sensitive data masking, token quotas, and usage tracking. [Read the Apigee post on Google Cloud to see how teams can run AI workflows with clearer oversight](https://discuss.google.dev/t/from-prompt-to-production-architecting-end-to-end-ai-workflows-in-apigee/415084).
* **Enhance security for Model Context Protocol servers on Cloud Run**   
  Help teams connect AI agents to internal tools while reducing credential management overhead and routing friction. By pairing [Cloud Run](https://cloud.google.com/run) custom OpenID Connect audiences with [Apigee](https://cloud.google.com/apigee) payload checks, teams can use short-lived tokens and keep regional routing flexible without static keys. [Read the guide to learn how to set it up.](https://discuss.google.dev/t/secure-an-mcp-server-on-cloud-run-with-custom-oidc-audiences-and-apigee/415104)
* **Diagnose GKE capacity constraints and automate the pull request that fixes them**Learn how to keep Google Kubernetes Engine workloads scheduling when zonal or regional capacity is tight using multi-family custom ComputeClasses, CapacityQuota (Preview), automated disk type selection, and GKE 1.37+ per-ComputeClass metrics. This walkthrough covers diagnosing Pending Pods, drafting CUD-aware manifests, and validating them with kubectl apply --dry-run=server across Compute Advisor (Preview) in the console, Google Agent Skills in your IDE, and experimental GitOps pull requests with open-source kube-agents.  
    
  [Read the technical guide](https://discuss.google.dev/t/stuck-in-pending-diagnose-gke-capacity-constraints-and-automate-the-pull-request-that-fixes-them/415746)
* **Real-time AI governance, FinOps, and routing with Apigee**Discover a practical blueprint for centralizing security, token-aware budget controls, and routing across generative AI and multi-agent workloads without slowing down developers. Join Apigee customer engineer Mathilde Leibenguth on Thursday, December 10, 2026, at 5:00 PM CET (11:00 AM EST) for a live end-to-end demo and access to a shared Git repository you can deploy right away. *(Note: This session will be presented in French, and you can use Google Meet’s live translation feature to follow along in your preferred language.)*[Register for the December 10 Community TechTalk](https://goo.gle/acttsessions)

### Nov 16 - Nov 20

* **Why your AI agent keeps forgetting: a 15 minute build on agent memory**  
  Agents that resend the full conversation get slower and more expensive, and agents that keep nothing forget users between sessions. In the latest AI Agent Clinic episode, Google Cloud engineer Laxmi Harikumar and developer Miles Libbey add long term memory to a voice agent built with Agent Development Kit (ADK). They compare 4 memory options (flat prompting, RAG, knowledge graphs and Memory Bank in Gemini platform) and show 3 ways to keep context small. [Watch the episode](https://youtu.be/RvJ6UpR2oj8) and get the code.
* **Cut background agent costs in half with the deferred tier on Gemini platform**The deferred service tier is generally available (GA) on the Gemini platform for the [Interactions API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/interactions), [Agent Development Kit (ADK)](https://adk.dev/), and [Deep Research](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/efficiency/autonomous-scheduling). Running multi-hour background loops through synchronous real-time inference introduces unnecessary cost and triggers 429 resource exhaustion errors at peak. Static batch inference offers a 50% discount only when all prompts sit in a fixed input file upfront, which breaks dynamic tool loops. On the Gemini platform, the new deferred service tier brings batch economics to dynamic, stateful, multi-turn agents. Instead of competing with live chat traffic, the scheduler routes latency-tolerant agent turns to spare global capacity at half the cost.  
    
  Set service\_tier="deferred" in ADK RunConfig or client.interactions.create() across gemini-4-argon, gemini-4-carbon, gemini-3.x models, and gemini-deep-research-1.0. Read the guides for the [Interactions API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deferred-tier), [ADK](https://adk.dev/agents/models/google-gemini/deferred-schedule/), and [Deep Research](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/efficiency/autonomous-scheduling).  
    
  + **50% discount and cache savings:** Completed turns receive 50% off Standard PayGo rates and stack with prompt caching. Cancelled, expired, or failed turns incur no charges.
  + **Managed queuing and state:** During peak traffic, the platform queues and retries turns server-side with zero 429 errors. Pass previous\_interaction\_id to chain turns and retain warm prompt caches.

### Nov 9 - Nov 13

* **More frontier model choice on Google Cloud: Anthropic’s Claude Fable 5.2 and Meta’s Muse model series.**

Developers now have even more flexibility to build, deploy, and scale with the right model for every workload on Google Cloud. Anthropic’s **Claude Fable 5.2** is now generally available in the Model Garden, bringing frontier intelligence to complex coding, scientific research, and multi-agent orchestration. Plus, Meta’s newest models—**Muse Spark 1.3**, **Muse Wonder**, and the efficient **Muse** **Ember**—are now available in public preview, giving teams seamless access to both proprietary and open-weight capabilities with enterprise-grade security.

Explore the models in the [model garden](https://console.cloud.google.com/agent-platform/publishers/anthropic/model-garden/claude-fable-5-2) today.

* **Next-Generation SecOps: SentinelOne and Google Cloud**Google Cloud and SentinelOne joined forces to solve the threat scaling challenge with a fundamentally re-architected integration. As a Google Unified Security (GUS) Recommended endpoint detection and response (EDR) partner, SentinelOne pairs Google Security Operations through an optimized direct integration and streamlined data schemas, delivering essential endpoint telemetry visibility to SecOps detection and agentic SOC pipelines while significantly reducing the total cost of ownership of the integration.   
    
  [Read more](https://cloud.google.com/blog/topics/partners/autonomous-defense-at-cloud-speed-with-sentinelone-and-google-security-operations)
* **Layered LLM guardrails on Apigee: Static rules, Model Armor, and NeMo Guardrails**   
  No single LLM guardrail catches every threat. A new technical guide and demo showcase how to use Apigee as an AI gateway to stack three complementary layers—deterministic static rules, semantic Google Cloud Model Armor filters, and flexible business logic via NVIDIA NeMo Guardrails. Together, they successfully intercepted 100% of benchmarked OWASP-mapped attacks without blocking safe prompts, running cheapest first to optimize performance and reduce token costs.   
    
  [Read the full guide](https://discuss.google.dev/t/layered-llm-guardrails-on-apigee-static-rules-model-armor-and-nemo-guardrails/412532)
* **Scale Gemma 3 reinforcement learning on GKE with NVIDIA NeMo RL, Custom ComputeClasses, and 8-NIC RDMA**Learn how to run distributed Group Relative Policy Optimization (GRPO) post-training for Gemma 3 on Google Kubernetes Engine (GKE). This end-to-end blueprint pairs GKE Custom ComputeClasses (with DWS Flex-Start and Spot fallback) and 8-NIC RoCE RDMA networking with NVIDIA NeMo RL and vLLM V1 to improve Gemma 3 mathematical reasoning accuracy.  
    
  [Read the technical guide](https://discuss.google.dev/t/scale-gemma-3-rl-on-gke-with-nemo-rl-custom-computeclasses-and-8-nic-rdma/412994)
* **Securely connect internal Cloud Run MCP servers to Gemini Enterprise**Learn how to connect Gemini Enterprise privately to internal StreamableHTTP Model Context Protocol (MCP) servers on Cloud Run using Egress Agent Gateway, Private Service Connect (PSC), FQDN-scoped Private Cloud DNS for Shared VPCs, and dual-header OAuth 2.0 + IAM authentication. Read the [technical guide on Google Developer Forums](https://discuss.google.dev/t/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/413067) and explore the reference implementation on [GitHub](https://github.com/MagnIeeT/ge-secure-cloud-run-mcp).
* **Building an adaptive AI gateway with Apigee for stateful multi-agent workloads**Multi-agent workloads often suffer from compounding context bloat, retry loops, and cross-agent state bleed.. Learn how to use Apigee as  a model-agnostic, stateful multi-agent control plane for Google ADK and Gemini Enterprise Agent Platform workloads. By enforcing turn-0 pre-warmed caching, in-flight trace compaction, tool loop recovery, and dynamic model tiering between Gemini Flash and Frontier models, teams can achieve up to 80% net FinOps cost savings.  
    
  [Read the full article to explore reference architectures and benchmark data](https://discuss.google.dev/t/building-an-adaptive-ai-gateway-with-apigee-for-stateful-multi-agent-workloads/409133).
* **Anthropic’s exponential growth on Pub/Sub**Discover how Anthropic, creators of the Claude AI models, uses Google Cloud Pub/Sub to power their cross-cloud telemetry and billing ingestion pipeline. Facing highly variable traffic and strict security mandates, Anthropic needed a secure, serverless messaging queue with zero manual partition management. By leveraging Pub/Sub with Private Service Connect, they built a highly efficient, zero-ETL architecture capable of seamlessly handling over 1 million events per second and 500 billion daily rows. Go behind the scenes in this [**case study**](https://cloud.google.com/customers/anthropic-pubsub?e=48754805) to learn how Anthropic reduced consumer latency by 88% and achieved sub-second end-to-end event delivery.
* **On-demand webinar: Architecting AI workloads with Pub/Sub**Data engineering in the AI era demands fundamentally different infrastructure. Whether you're training a custom foundation model or deploying autonomous agents, you need a messaging backbone that handles bursty traffic with enterprise security and zero operational overhead. Dive into Pub/Sub’s capabilities for the AI era, reference architectures & best practices for emerging AI applications, and how Anthropic powers their telemetry pipelines with Pub/Sub in [**this free on-demand webinar**](https://cloudonair.withgoogle.com/events/architecting-real-time-ingestion-2026).

### Nov 2 - Nov 6

* **Security for AI workloads with Model Armor**Securing generative AI applications requires robust runtime protection against prompt injection and malicious inputs. Join Nicola Cardace on Thursday, November 19, 2026, at 5:00 PM CET for a Community TechTalk exploring how to safeguard enterprise AI workloads using Model Armor. Discover practical patterns for implementing active model defense across your LLM endpoints.   
    
  [**Register for the November 19 Community TechTalk**](https://goo.gle/acttsessions)
* **A5X accelerated by NVIDIA Vera Rubin NVL72 is now Generally Available**Get the most out of A5X instances with Google Cloud’s AI Hypercomputer. Bringing together compute, storage, networking, and software co-designed as a single system.

  **[Read more](https://cloud.google.com/blog/topics/ai-infrastructure/google-cloud-infrastructure-at-nvidia-gtc-berlin-2026)**

### Oct 26 - Oct 30

* **Simplify PostgreSQL Monitoring with the New AlloyDB Omni Web UI**The newly released **AlloyDB Omni Web UI** delivers a centralized, graphical dashboard that simplifies the management of self-managed PostgreSQL workloads across hybrid, multi-cloud, and air-gapped environments. This browser-based console provides database administrators with deep, real-time insights into cluster health, hardware utilization, and active database connections. It also features built-in query diagnostics and performance tracking for AlloyDB’s columnar engine, enabling quick troubleshooting of bottlenecks without manual terminal commands. To learn more about setting up this monitoring interface, read the full [AlloyDB Omni Web UI Blog Post](https://cloud.google.com/blog/products/databases/alloydb-omni-delivers-a-web-ui-for-cluster-observability?e=48754805).
* **Leveraging "Antigravity" to architect high performance semantic model routers in Apigee**Semantic model routing replaces rigid static paths with a lightweight helper model to dynamically classify and dispatch intent-driven LLM traffic. Join Saravanakumar Rajagopal on Thursday, November 12, 2026, at 5:00 PM CET for a Community TechTalk exploring how to leverage Antigravity and skills to architect these intelligent multi-provider routing patterns natively inside Apigee. Discover how to optimize your AI infrastructure and enhance flexibility at scale.  
    
  [**Register for the November 12 Community TechTalk**](https://goo.gle/acttsessions)

### Oct 19 - Oct 23

* **From prompt to production: End-to-end AI workflows in Apigee**Deploying an enterprise AI gateway does not require deep API or machine learning expertise. Using declarative workflows in Apigee, teams can spin up a fully governed LLM gateway in minutes using a few environment variables. Join Luis Cuellar on Thursday, October 29, 2026 for a Community TechTalk exploring end-to-end AI workflows. Discover how to layer essential defenses—including Model Armor for prompt protection, Cloud Data Loss Prevention (Cloud DLP) for sensitive data redaction, rate limiting, and response caching—before routing autonomous agent interactions through your gateway filters.  
    
  [**Register for the October 29 Community TechTalk**](https://goo.gle/acttsessions)
* **Zero Standing Privileges with PAM: On-Demand Temporary Access for Humans and AI Agents**AI agents now hand work off to other agents, risking stacked privileges and overpermissioning. Because agents plan their actions on the fly, permanent admin access means one hallucination can cascade into production. Join us on Wednesday, November 18, 2026, at 8:30 AM PST to see how Google Cloud [Privileged Access Manager](https://docs.cloud.google.com/iam/docs/pam-overview) (PAM) brings Zero Standing Privileges to AI delegation, putting humans in command with cloud-native control that doesn't slow developers down.  
    
  **[Register for the November 18 webinar](https://www.brighttalk.com/webcast/18282/677724?utm_source=Social)**
* **Streaming comes to API Gateway: real-time and AI-ready APIs**Native streaming support is now in Public Preview for API Gateway, enabling you to run real-time and AI workloads behind your existing gateway. You can now route Server-Sent Events (SSE), WebSockets, gRPC, and chunked transfer encoding without modifying your API spec or managing a split estate. This update also strengthens integration with the Gemini platform, allowing you to stream responses from Gemini, Claude, and OpenAI gpt-oss models seamlessly while maintaining consistent authentication, rate limiting, and observability.  
    
  **[Read the blog to get started](https://goo.gle/4kaeg90)**

### Oct 12 - Oct 16

* **AI tokenomics in action: Enforcing tiered token budgets with Apigee**Scaling artificial intelligence across an enterprise requires clear token governance to keep LLM spend predictable across departments. Join Tarun Abraham on Thursday, November 5, 2026 for a Community TechTalk on AI tokenomics. Discover how to use Apigee to enforce isolated, tiered token budgets and model access for each team—such as assigning Engineering a dedicated budget for Gemini Pro while covering mixed usage for Marketing—without changing application code. Attendees will also gain access to a sample codebase featuring a reusable Shared Flow.  
    
  [**Register for the November 5 Community TechTalk**](https://goo.gle/acttsessions)

### Sept 28 - Oct 2

* **Claude Sonnet 5.5 is now available on Google Cloud.** Built for focused coding and knowledge work, it delivers stronger performance for feature development, and creating presentation-ready documents, while offering more intelligence with  a lower cost per task for most work at faster speed.

  Deploy Sonnet 5.5 directly from Model Garden with Google Cloud’s enterprise security, scale, and governance built in. **[Try it now](https://cloud.google.com/products/model-garden/claude)**.
* **Mastering Storage Management with Storage Intelligence**In our new blog, explore practical strategies to modernize storage operations using Storage Intelligence Advisor and enhanced Batch Operations. See how customers like Shipt and Palo Alto Networks are using these features to manage their estates at scale. Today, Storage Intelligence is used by 25 of the top 50 GCS customers. 2 in 3 customers have Storage Intelligence enabled for over 90% of their storage footprint.  
    
  **[Explore best practices on our blog](https://cloud.google.com/blog/products/storage-data-transfer/storage-intelligence-advisor-and-batch-operations-updates)**
* **Cut Gen AI costs by 70% with Apigee X dynamic routing**Generative AI deployments face a harsh cost-performance trade-off: static model selection either wastes budget or compromises quality. Discover how to build an Intelligent AI Gateway using Apigee X to dynamically evaluate prompt complexity in real-time. This new blueprint automatically routes simple queries to lightweight models (like Gemini 3.5 Flash Lite) and complex reasoning tasks to advanced models (like Gemini 3.7 Flash), achieving over 70% cost savings without sacrificing output quality.   
    
  [**Read the guide to optimize your Gen AI architecture**](https://goo.gle/4ycN5Pf)
* **AI Agent Clinic launches new hands-on session on production agent evaluations**A new episode of the AI Agent Clinic is now available showing organizations how to move past manual "vibe checks" to build robust, production-grade agent evaluations. In this hands-on session, Google Cloud engineer Dani Zamora and Matthew Feroz (Merge) take DocsHound, an open-source LangGraph agent, and build an end-to-end eval pipeline in under an hour. Learn how to standardize multi-turn traces across any framework using OpenTelemetry and OpenInference, pair LLM judges with deterministic checkers, and catch silent quality regressions before shipping.   
    
  [**Watch here**](https://youtu.be/wPdoZRbvaF4?si=9JrwgwVLzOepNmqq&t=1)
* **Drive AI impact: Join Google's Agentic Data Cloud event on Nov 4**Every enterprise plans to adopt agentic AI within two years, but data bottlenecks hold them back—AI accesses just 45% of enterprise data today (*MIT, 2026*). Google's Agentic Data Cloud provides the trustworthy foundation and real-time context AI needs. [Join our product leaders November 4th](https://cloudonair.withgoogle.com/events/trusted-agents-real-outcomes-agentic-data-cloud) to explore the latest innovations across databases, analytics, business intelligence, and storage, and get direct answers in our executive Q&A with Google Data Cloud VP & GM Andi Gutmans.   
    
  [**Register today!**](https://cloudonair.withgoogle.com/events/trusted-agents-real-outcomes-agentic-data-cloud)

### Sept 21 - Sept 25

* **Master MCP tool authorization and agent governance with Apigee**While the Model Context Protocol (MCP) solves interoperability for autonomous AI agents, chained actions like CRM edits or database queries quickly expose systems to unauthorized execution. Join our technical deep dive on Thursday, October 1, 2026, at 5:00 PM CEST featuring Christophe from Google Cloud. Learn how positioning Apigee between MCP clients and enterprise backends enables fine-grained authorization (FGA), complete audit trails, and policy evaluation via emerging standards like OpenID AuthZEN.  
    
  Language and accessibility note: This session will be hosted in French, but non-French speakers can follow along seamlessly by turning on Google Meet live translated captions to read in English, Spanish, German, Portuguese, or Italian.  
    
  [**Register for the October 1 Community TechTalk**](https://rsvp.withgoogle.com/events/apigee-emea-office-hours-2024/sessions#:~:text=Gouvernance%20des%20Agents%20%3A%20Ma%C3%AEtriser%20l%27autorisation%20des%20tools%20MCP%20avec%20Google%20Apigee)
* **Apigee Trace Viewer Tutorial: Capturing & Analyzing Proxy Traces**Streamlining API proxy debugging just got easier with a new tutorial by Apigee Customer Engineer Tyler Ayers. The guide covers end-to-end instructions for capturing debug traces in both Google Cloud Apigee X (or Hybrid) and the local Apigee Emulator, extracting trace JSON data via the web UI or automated REST APIs, and analyzing execution flows, variable mutations, and latency bottlenecks using the open source Apigee Trace Viewer.   
    
  **[Read the Apigee Trace Viewer guide today.](https://goo.gle/4746upt)**
* **Automate Apigee proxy testing locally**Catching errors early saves time and money. A new tutorial by Apigee customer engineer Tyler Ayers shows how to use the Apigee Local Emulator for automated testing. Learn to run tests locally, integrate them into CI/CD pipelines, and deploy on Google Cloud Run for shared sandboxes. This approach provides instant feedback and zero cloud costs, helping teams speed up deployment cycles.  
    
  **[Read the tutorial](https://goo.gle/4hAQYHL)**
* **Scale your enterprise multi-agent systems with Apigee**Deploying multi-agent architectures in production introduces critical hurdles around security, operational control, and runtime expenses. Discover how Apigee API Hub provides a central discovery surface to eliminate agent sprawl across tools, Model Context Protocol (MCP) servers, and enterprise APIs. Learn how to turn existing backend services into secure MCP tools using Agent Gateway guardrails, while applying semantic caching and intelligent model routing to keep compounding token costs predictable.  
    
  Join Google Cloud **in Chicago in Oct.15 for The AI Evolution.** **[Reserve your seat for Chicago](https://goo.gle/45e67I0)**

* **Automate Apigee proxy testing with the Apigee Local Emulator**Waiting on remote deployments to validate API proxy logic slows down release cycles and increases infrastructure overhead. Join Nigel Walters on Thursday, October 8, 2026, at 5:00 PM CEST for a Community TechTalk on shift-left testing for Apigee. Discover how to use the Apigee Local Emulator and apigee-emulator-service to run sub-second assertion suites on local machines, automate CI/CD checks in GitHub Actions, and deploy ephemeral preview sandboxes on Google Cloud Run.  
    
  [**Register for the October 8 Community TechTalk**](https://goo.gle/acttsessions)
* **Now in Public Preview: AI-assisted EKS-to-GKE migrations with deterministic guardrails**Migrating complex Kubernetes estates from AWS EKS to GKE is traditionally high-friction and error-prone. Now in Public Preview, **GKE Agentic Migration** is an open-source agent plugin that replaces ad-hoc LLM prompting with an AI-assisted migration workflow protected by deterministic guardrails.  
    
  Running locally in your development harness, it indexes source IaC, maps cloud-specific primitives (such as Karpenter to Custom Compute Classes), and validates configurations offline—delivering reviewable pull requests and data-migration runbooks with zero live cluster mutations.  
    
  Learn more in the **[announcement blog](https://cloud.google.com/blog/products/containers-kubernetes/gke-agentic-migration?e=48754805)** and **[try the plugin on GitHub](https://github.com/gke-labs/gke-agentic-migration.)**.
* **Claude Opus 5.5 is now available on Google Cloud.** Built for everyday complex tasks, it delivers stronger agentic coding, research, and analysis while handling long-running work at a lower cost per token. Google Cloud continues to provide enterprise customers with broad model choice to build, deploy, and scale their AI agents securely.   
    
  **Try it [here](https://console.cloud.google.com/agent-platform/publishers/anthropic/model-garden/claude-opus-5-5).**
* **Import Delta Lake tables with Dataflow Job Builder!**Migrating to borderless Lakehouse just got a lot easier. You can now import Delta Lake tables stored in Cloud Storage using [**Dataflow Job Builder**](https://docs.cloud.google.com/dataflow/docs/guides/job-builder), a no-code/low-code interface for authoring Dataflow pipelines. Because Dataflow is a fully managed service, you are spared the overhead of provisioning and managing virtual machines. For step-by-step guidance, check out the documentation [here](https://docs.cloud.google.com/dataflow/docs/guides/delta-lake-df-lakehouse-integration).

### Sept 14 - Sept 18

* **Storage Intelligence Advisor for Google Cloud Storage is now GA**Google Cloud Storage customers can now manage cloud storage more effectively with **Storage Intelligence Advisor**, delivering curated metrics, automated anomaly detection, and actionable recommendations right out of the box, with zero setup required.  
    
  Advisor baselines activity across your projects and automatically detects four key anomalies: surges in operations, unexpected rises in cross-region egress, and spikes in errors. Each finding includes deep drill-down visibility into the resources driving the change, alongside prescriptive steps to remediate issues before they impact performance or cost.  
    
  [Learn more to get started with Storage Intelligence Advisor](https://docs.cloud.google.com/storage/docs/storage-intelligence/advisor-overview).
* **Build private WebSockets from Apigee X to Cloud Run**Real-time AI agents and streaming architectures often require persistent, bidirectional connections. A new implementation guide by Apigee Customer Engineer Joel Gauci demonstrates how to establish private southbound connectivity between Apigee X and Cloud Run. Using Private Service Connect (PSC) and a Regional Internal Application Load Balancer, teams can enforce API governance and security policies at the edge while keeping backend services completely isolated from the public internet.  
    
  [Explore the step-by-step guide and open-source code](https://goo.gle/4h4ABlh)
* **Connecting Gemini Enterprise Agent Runtime to Apigee with Private Service Connect**   
  Deploying autonomous AI agents often presents security, compliance, and cost challenges. A new reference guide details how to build an end-to-end, private architecture between Gemini Enterprise Agent Runtime and Apigee. This design helps protect internal backends and manage token quotas.   
    
  [Read the full community guide and deploy the code](https://goo.gle/4h4PAMd)
* **Discover what’s new and next in Apigee**As enterprise architectures adapt to generative AI and autonomous workflows, Apigee is expanding its proven platform capabilities to support modern AI gateway use cases alongside traditional API management. Join our session on Thursday, September 24, featuring Apigee Product Manager Geir Sjurseth. Get an inside look at recent product releases, explore architectural patterns for securing models and agents, and bring your questions for the live Q&A.  
    
  [**Register for the September 24 Apigee product update**](https://goo.gle/4y4j44A)
* **Managed Service for Apache Kafka supports clusters with public Internet access!**With [**Managed Kafka public clusters**](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/networking-kafka#connect-clients-to-a-public-cluster), you can now produce and consume messages from clients outside your VPC—including your local machine, for faster, frictionless testing. Public clusters unlock use cases like IoT devices, retail storefronts, and telco network towers. Enable public access on new or existing clusters via the Google Cloud console, gcloud CLI, or REST API. [Spin up your first public cluster](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/create-cluster), or reach out to kafka-hotline@google.com with questions.
* **Stream data directly into Bigtable using Bigtable subscriptions, now in Preview!**You can write Pub/Sub messages to a Bigtable table with zero ETL with [**Bigtable subscriptions**](https://docs.cloud.google.com/pubsub/docs/bigtable-subscriptions). No pipelines, no code, delivered by the serverless, zero-ops experience you already know with Pub/Sub. Power your AI workloads, from model telemetry to real-time context engineering, without the overhead of managing complicated ETL pipelines. Built to be dependable, with native support for dead-letter topics. [Try the feature today](https://docs.cloud.google.com/pubsub/docs/bigtable-subscriptions)!

### Sept 7 - Sept 10

* **Why Your Voice Agent Needs Session Auditing**Moving voice agents to production demands robust quality monitoring. This guide dives deep into the inner workings of the Agent Development Kit (ADK) responsible for audio session auditing. Learn how the ADK's `save_live_blob` feature intercepts, buffers, and stores raw audio chunks during active Gemini Live sessions. We explore building an automated post-processing pipeline to seamlessly stitch these fragments into cohesive, playable audio files. Discover how to leverage these vital audio audit trails to monitor real-world interactions, diagnose failures, and ensure enterprise-grade reliability. [Read the full guide here](https://discuss.google.dev/t/why-your-voice-agent-needs-session-auditing-and-how-to-build-it/390882).
* **AlloyDB Omni Red Hat RPM Orchestrator now Generally Available**[AlloyDB Omni Red Hat RPM orchestrator](https://docs.cloud.google.com/alloydb/omni/docs/redhat-orchestrator-overview) is now Generally Available. The AlloyDB Omni Red Hat RPM orchestrator offers a new way to manage PostgreSQL-compatible workloads on bare metal or VM platforms, combining the high performance of AlloyDB, access to generative AI features and Gemini models to build AI agents and applications, and full automation. The orchestrator simplifies cluster provisioning and lifecycle management by allowing you to define reference architecture specifications, customizable by adjusting instance parameters, node configurations, and networking options — discover all details in [full blog post](https://cloud.google.com/blog/products/databases/alloydb-omni-rpm-orchestrator-is-generally-available).

### Aug 31 - Sept 4

* **Automate VM guest software lifecycle with VM Extension Manager, now GA**Google Cloud VM Extension Manager is now generally available, eliminating the need for custom startup scripts to manage guest OS extensions across Compute Engine fleets. Define declarative, project-wide policies that enforce desired software states across all regions and zones. Benefit from continuous drift detection with automatic self-healing, multi-zone phased rollouts with automated rollbacks on failure, and centralized fleet health visibility integrated with Cloud Monitoring.  
    
  Explore [VM Extension Manager documentation](https://docs.cloud.google.com/compute/docs/vm-extensions/about-global-policies)
* **Assess Apigee migrations without a target environment**Planning a migration to Apigee X or Hybrid? You can now assess your legacy Apigee Edge SaaS or OPDK environment earlier in your planning cycle. Using the updated --skip-target-validation flag in the Apigee Migration Assessment Tool, teams can generate a full inventory and establish scope baselines before target infrastructure or IAM credentials are provisioned.  
    
  [Read the guide to learn more.](https://goo.gle/4iKScRI)
* **Claude Fable 5.1 is now available on Agent Platform**. It brings performance improvements over Fable 5 across reasoning, full-lifecycle coding, multi-tool workflows, and knowledge work.

  Anthropic also announced Enterprise Frontier Safeguards, a solution that gives customers the option to safely deploy Anthropic’s most capable models while storing their data in cloud infrastructure they control.

  We continue to offer enterprise customers options across frontier models to build, deploy, and scale securely on Google Cloud.

### Aug 24 - Aug 28

* **Grok 4.6 is now available in Preview on Gemini Enterprise.** xAI's most capable model, built for coding, agentic tasks, and knowledge work, Grok 4.6 joins Grok 4.3 and Grok 4.20 in Model Garden and becomes the flagship of the Grok family. It supports reasoning, function calling, and structured output for multi-step agentic workflows, and accepts text and image input.  
    
  [Get started today](https://console.cloud.google.com/agent-platform/publishers/xai/model-garden/grok-4.6)
* **Empowering autonomous agents with advanced security governance**  
  AI agents offer incredible productivity gains, but granting them access to read emails, query databases, and trigger APIs introduces critical new security risks. In fact, 79% of tech leaders cite security and governance as their biggest challenge to scaling AI. Traditional tools are no longer enough to handle automated threats like prompt injection and dynamic permissions. Discover how forward-thinking enterprises are using secure-by-default design, agent identity governance, and human-in-the-loop controls to deploy agents with confidence.  
    
  [Read more](https://cloud.google.com/blog/topics/ai-infrastructure/state-of-ai-infrastructure-report-agent-governance-and-security?e=48754805)
* **Stateful processing is available in BigQuery continuous queries in Preview**[Stateful operations](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction#supported_stateful_operations) significantly expand what’s possible with BigQuery continuous queries. This feature allows users to leverage functions like JOINs, aggregations, and windowing functions directly in their streaming queries. Now you can calculate metrics over time (for example, a 30-minute average) to power your downstream applications and AI agents with much richer, real-time signals.
* Try out our feature [here](https://docs.cloud.google.com/bigquery/docs/continuous-query-joins) and share your feedback with bq-continuous-queries-feedback@google.com!
* **Synthetic data generator tool is available for Managed Service for Kafka**You’ve launched your first Kafka cluster. Now what? The next thing to do is to produce some data to the cluster, but that involves modifying a client application somewhere or spinning up a virtual machine. The synthetic data generator tool, now generally available, can start sending mock data to your cluster in 3 clicks, and will get data streaming into your cluster in less than two minutes. The perfect utility for those moments you just want to test your cluster and new features. Try [our quickstart](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/quickstart-synthetic-data) today!
* **Dataflow pipeline updates are faster & more flexible**[Dataflow pipeline updates](https://docs.cloud.google.com/dataflow/docs/guides/upgrade-guide)can now stop-and-replace pipelines, a major addition to the existing in-place-update feature. The new parallel pipeline option accelerates the migration between the old & new pipeline, resulting in reduced disruption to your business. You can also set a timeout on drains that prevents runaway costs for your pipeliness in the event of stuck processing. This feature is generally available. Try it [here](https://docs.cloud.google.com/dataflow/docs/guides/updating-a-pipeline)!

### Aug 17 - Aug 21

* **Webinar: Agent Identity as the backbone for secure AI innovation**  
  An AI agent with a stolen API key looks identical to a legitimate one. As autonomous agents scale across enterprise systems, static credentials and legacy IAM policies can no longer keep up with machine-speed execution. Join Shaun Liu, Product Manager at Google Cloud, on August 27 at 1 PM ET to explore Google Cloud’s vision for unifying agent, human, and nonhuman identity into a workload-centric platform using verifiable cryptographic identities (SPIFFE, ID-JAG, OAuth).  
    
  [Register for the webinar now](https://www.brighttalk.com/webcast/18282/673389?utm_source=Social)

### Aug 10 - Aug 14

* **Diagnosing Apigee Hybrid Cassandra Read Latency for Peak Performance**Diagnose real-time Cassandra read latency and resolve API key verification bottlenecks in Apigee Hybrid with this step-by-step troubleshooting guide. Learn how to deploy a debugging client and query performance tables to maintain sub-millisecond response times.   
    
  [*Read the Apigee Hybrid Cassandra Troubleshooting Guide*](https://goo.gle/4bXcW4w)
* **Keep moving with agents! The All Things Agentic Hackathon is officially live.**We're challenging builders to build next-generation agents that take on the busy work and handle the heavy lifting in the background using Gemini 3.5 and Google Cloud. Compete for your share of $190,000 in prizes, cash, and Google Cloud credits! Submissions are open from August 3, 2026, to August 31, 2026.  
    
  [Learn more and register](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud/allthingsagentichackathon.devpost.com). [Sign up](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud/g.dev/cloud/all-things-agentic) for GEAR to get exclusive updates and your badge. #AllThingsAgenticHackathon
* **Accelerate PostgreSQL migrations using Gemini in Database Migration Service**Enterprise database migrations often stall during the "last mile" of translating legacy stored procedures, triggers, and custom functions from Oracle or SQL Server. Database Migration Service (DMS) now provides AI-assisted code conversion powered by Gemini in Databases. By combining deterministic compiler rules for 1:1 syntax with Gemini contextual synthesis for complex procedural blocks, DMS converts legacy code into native PostgreSQL and AlloyDB with full schema awareness and side-by-side validation.  
    
  [Read the full blog post](https://cloud.google.com/blog/products/databases/accelerate-postgresql-migrations-with-gemini-in-dms) to learn how to streamline your database code conversion.
* **Compute Flex CUDs now available for G2 and G4 GPU VMs**[Compute Flexible Committed Use Discounts (Flex CUDs)](https://cloud.google.com/compute/docs/instances/committed-use-discounts-overview#spend_based) are now available for **G2 (NVIDIA L4)** and **G4 (NVIDIA RTX Pro 6000) VMs**. You can now lock in predictable savings while retaining the flexibility to adapt across VM families, migrate between regions, and combine general-purpose compute, GKE, Cloud Run, and G2 & G4 GPU VMs under a single spend commitment. Flex CUDs for G-series VMs let you lock in savings today while preserving the agility to upgrade to latest hardware without disruption!  
    
  Explore [VM instance pricing](https://cloud.google.com/compute/vm-instance-pricing) or learn more about [Flex CUDs](https://cloud.google.com/compute/docs/instances/committed-use-discounts-overview#spend_based).
* **Rapid Bucket accelerates the training and checkpoint performance in PyTorch Ecosystem via GCSFS**With the release of GCSFS [2026.8.0](https://github.com/fsspec/gcsfs/releases/tag/2026.8.0), organisations can now unlock maximum ROI from their AI/ML infrastructure by eliminating data starvation on GPUs in PyTorch ecosystem when they are using Frameworks like Dask, Pandas, PyTorch , PyTorch Lightning, Hugging Face Datasets, Ray dataetc. By making adaptive concurrent prefetching the default, GCSFS dynamically predicts and background-fetches sequential read patterns—boosting single-file throughput by 5x, and scaling up to 21 GiB/s , saturating the NIC when paired with [Rapid Bucket](https://docs.cloud.google.com/storage/docs/rapid/rapid-bucket). Saturating the NIC translates to significantly improved [accelerator goodput](https://cloud.google.com/blog/products/ai-machine-learning/goodput-metric-as-measure-of-ml-productivity) and reduced training wait times with zero integration friction. Training and checkpoint restore workflows benefit from intelligent memory management that automatically drains the buffer during random reads to completely avoid bandwidth or memory penalties.

### Aug 3 - Aug 7

* **Navigate data sovereignty and AI innovation with hybrid cloud**  
  For enterprises facing strict compliance rules, keeping sensitive data on-premises often means missing out on cutting-edge AI. Data from the 2026 State of AI Infrastructure report reveals that 52% of IT leaders are adopting hybrid cloud strategies to bridge this gap. Our latest blog post explores how Google Distributed Cloud (GDC) helps organizations deploy connected or air-gapped models to run advanced AI entirely within secure environments—mitigating geopolitical risks without sacrificing innovation. [Read more](https://cloud.google.com/blog/topics/hybrid-cloud/state-of-ai-infrastructure-report-on-hybrid-cloud-and-gdc).
* **SAP and Google Cloud Launch BDC Connect for BigQuery**For years, enterprises have struggled with the cost, risk, and complexity of moving mission-critical SAP data into advanced analytics platforms. The general availability of SAP Business Data Cloud (BDC) Connect for BigQuery marks a turning point. By introducing revolutionary zero-copy, bi-directional data sharing, this new capability seamlessly bridges SAP systems with Google Cloud's powerful data and AI ecosystem. Instead of wrestling with manual data duplication and lost business context, organizations can now eliminate silos, dramatically lower their analytics costs, and rapidly deploy trustworthy, agentic AI solutions grounded in real-time operational reality. [Read the full announcement to learn how to transform your data strategy](https://cloud.google.com/blog/products/sap-google-cloud/sap-and-google-cloud-launch-bdc-connect-for-bigquery?e=48754805).
* **Google Cloud Cortex Framework version 7 is now generally available!**This release helps you modernize your data architecture for AI agent readiness, enabling you to quickly deploy, customize, and extend robust data products while simplifying orchestration and reducing infrastructure overhead. It provides [data product accelerators](https://docs.cloud.google.com/cortex/docs/data-product#available_data_products) for SAP-sourced data to build trusted, high-quality [data products](https://docs.cloud.google.com/cortex/docs/data-product) ready for advanced analytics and agentic use cases. The Framework integrates with Google Cloud products including [BigQuery](https://docs.cloud.google.com/bigquery/docs), [Dataform](https://docs.cloud.google.com/dataform/docs), [Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs), and [Gemini Enterprise Agent Platform](https://cloud.google.com/products/gemini-enterprise-agent-platform). Learn more in our [announcement blog](https://cloud.google.com/blog/products/sap-google-cloud/cortex-framework-v7-power-ai-agents-with-sap-data-faster?e=48754805), [technical documentation](https://docs.cloud.google.com/cortex/docs/overview), or try a [demo deployment](https://docs.cloud.google.com/cortex/docs/demo-deployment) today.
* **From API Management to AI Gateway with Apigee**Massive LLM adoption unlocked automation but exposed critical vulnerabilities, from unpredictable token costs to security risks like prompt injection. Without central management, organizations face accelerated technical debt. Learn how to transform Apigee into an enterprise AI Gateway to centralize governance. This architectural roadmap details how to utilize semantic cache to optimize token costs, implement prompt protection policies for security, and productize tools using the emerging MCP standard.  
    
  [**Read the full architectural roadmap on the Apigee Community Hub**](https://goo.gle/44PIO7p)
* **Centrally govern enterprise AI traffic with Apigee AI Gateway**Manage, track, and secure model communication across your entire infrastructure from a single pane of glass. In a new video walkthrough, Principal Architect Tyler Ayers demonstrates how Apigee AI Gateway simplifies agentic governance. Learn how to transparently proxy model traffic, log real-time token counts, and apply runtime security quotas without impacting your developer workflow.  
    
  [Watch the Apigee AI Gateway demo](https://goo.gle/44bBi6q)
* **Maximize Provisioned Throughput Utilization**Sudden traffic micro-spikes can exceed per-second quotas, triggering 429 errors or forcing overflow into shared resource pools. A new architectural guide demonstrates how to build a serverless "shock absorber" using Cloud Run and Google Cloud Tasks. By decoupling request ingestion from execution, this queue-based pattern flattens volatile traffic bursts and smoothly drips requests to Gemini at your exact quota rate, maximizing Provisioned Throughput utilization while eliminating job failures during peak usage. [Read the step-by-step setup guide](https://medium.com/google-cloud/smoothing-spiky-llm-traffic-maximize-provisioned-throughput-utilization-with-a-queuing-176753d96818).
* **Eliminate security blindspots in agentic tool interactions**Unmonitored agentic tool calls via the Model Context Protocol (MCP) can introduce critical security risks to your enterprise architecture. Join our technical deep dive on Thursday, August 13, to discover how to position Apigee as a centralized security gateway. Featuring the new ParsePayload policy and payload operations groups in API Products, this session demonstrates how to enforce granular tool filtering, manage execution quotas, and scale secure agent ecosystems without impeding developer velocity.   
    
  [**Register for the August 13 Community TechTalk**](https://goo.gle/4y4j44A)

### Jul 27 - Jul 31

* **Data Cloud and Apigee CDMX: The AI Agent Evolution | August 12, 2026**Enterprise AI demands evolution beyond basic conversational assistants. To generate real value, AI models must connect with the organization's core systems and live data sources. Join us this August 12 at **Google CDMX** for the exclusive event **AI Evolution: Powering Tomorrow's Enterprise**. Learn how to design an agile and secure ecosystem by unifying the power of Gemini, Apigee, and data agent technologies through practical demonstrations led by Google Cloud engineers.  
    
  Secure your spot for the in-person session in Mexico City [**Register now!**](https://goo.gle/3TyS9hg)
* [**Vast Edge**](https://vastedge.com/), built on GCP, launches the first live recovery interface for cloud backups, enabling IT teams to inspect backup contents in real time. This transforms backups from a blind, log-based process into an interactive platform where teams can **instantly search, preview, and validate the exact data available for restore**.  
    
  This platform protects Google Workspace, NetSuite, Salesforce, Workday and many SaaS environments, providing complete visibility and enterprise-grade oversight.  
    
  Visit[**Vast Edge Backup & Disaster Recovery**](https://vastedge.com/backup-and-disaster-recovery) and get a free trial of their backup solutions on the GCP Marketplace for[**Google Workspace Backup**](https://console.cloud.google.com/marketplace/product/vastedge-public/google-workspace-backup-restore?hl=en),[**NetSuite Backup**](https://console.cloud.google.com/marketplace/product/vastedge-public/netsuite-backup-restore?hl=en),[**Salesforce Backup**](https://console.cloud.google.com/marketplace/product/vastedge-public/salesforce-backup-restore-vastedge?hl=en),and[**Workday Backup**](https://console.cloud.google.com/marketplace/product/vastedge-public/workday-backup-restore-vastedge?hl=en)**.**

### Jul 20 - Jul 24

* **Claude Opus 5, Anthropic’s latest model, is now available on Agent Platform.** It brings performance improvements over Opus 4.8 across coding, long-running agents, and knowledge work.The model is Zero Data Retention (ZDR) compatible. For safety, high-risk workflows — such as penetration testing or exploit generation — it will notify you and fall back to Opus 4.8.We’re excited to continue to offer enterprise customers options across frontier models to build, deploy, and scale AI securely. Try it [here](https://console.cloud.google.com/agent-platform/publishers/anthropic/model-garden/claude-opus-5).
* **Apigee Northam Roadshow 2026 | The AI Agent Evolution: Powering Tomorrow's Enterprise**AI is evolving. As your organization deploys autonomous agents, the integration between APIs and models becomes critical. Join Google Cloud specialists for an exclusive day of deep-dive sessions and live demos. Discover how the unified power of Apigee and the Google Cloud Agent Platform allows you to build, govern, and scale high-performance AI agents with complete control.  Call to Action: [Register for Sunnyvale](https://goo.gle/4gOIblK) | [Register for NYC](https://goo.gle/3TLCPhi) | [Register for Chicago](https://goo.gle/45e67I0)
* **Deploy an Apigee Proxy for MCP Registry Discovery**Learn how to deploy an Apigee X proxy to format Apigee API Hub data into the Model Context Protocol (MCP) Registry format. This tutorial by Tyler Ayers guides developers through cloning the sample repository, deploying using the Apigee Feature Templater (aft), and testing the endpoint to make API data easily discoverable by coding agents.   
    
  [Read the full community tutorial to get started.](https://goo.gle/3RTus2N)
* **Simplify AI Infrastructure: Getting Started with Apigee AI Gateway**Managing a complex AI landscape with multiple backend environments can present significant operational and governance challenges. A new tutorial walks you through how to build a unified API proxy using Apigee AI Gateway. By establishing a single, secure entry point for all model traffic, teams gain access to real-time analytics, comprehensive tracing, and financial operations auditing—completely seamlessly, and with absolutely no modifications required to client environments or user configurations.   
    
  [Read the step-by-step setup guide](https://goo.gle/4wI5Por)
* **Your AI agents are ready. Is your data?**The biggest bottleneck to scaling AI isn't the models—it's giving them access to business context. As enterprises move to proactive systems of action, legacy infrastructure often buckles under the nonlinear speed of AI agents. Google Cloud’s new Agentic Data Cloud, built on AI-native infrastructure, solves this by unifying data, AI models, and operational databases. Discover how a borderless Lakehouse and active Knowledge Catalog can empower your AI agents with trusted, real-time context without unnecessary engineering overhead. [Read more](https://cloud.google.com/blog/topics/ai-infrastructure/state-of-ai-infrastructure-report-and-the-agentic-data-cloud).
* **Secure and govern your AI at Apigee AI Horizon in London**Moving AI from basic prompts to complex agentic workflows requires trust and control. Join us on Tuesday, 1st September 2026 at Google London for our 5th edition of Apigee AI Horizon. Discover how Google Cloud product leaders and architects are using Apigee and Model Armor to secure LLM APIs, implement policy controls, and manage token consumption. Do not miss this one—register soon!  
    
  [Secure your spot for AI Horizon London](https://goo.gle/4b8XamT)

### Jul 13 - Jul 17

* **Resource-Based CUD Sharing is Now Enabled by Default**  
  Starting **June 16, 2026**, the default setting for Google Cloud **Resource-based Committed Use Discount (CUD)** sharing will change from disabled to **enabled** for new billing accounts and eligible existing accounts without active CUDs. This update automatically maximizes your savings by pooling underutilized discounts across your resources.  
    
  You retain full control and can adjust your CUD sharing preferences at any time by changing your CUD scope configuration. For instructions, see [Enable CUD sharing](https://docs.cloud.google.com/compute/docs/committed-use-discounts/share-resource-cuds-across-projects#turning-on-committed-use-discount-sharing) or [Disable CUD sharing](https://docs.cloud.google.com/compute/docs/committed-use-discounts/share-resource-cuds-across-projects#turning-off-committed-use-discount-sharing).
* **Webinar for India: Google Cloud for EdTech: Optimizing Traffic and Token Governance at Scale**API traffic surges and AI model integration are reshaping the EdTech landscape. Join Satyam Maloo for the webinar **Google Cloud for EdTech: Optimizing Traffic and Token Governance at Scale** on July 23, 2026. Learn to implement advanced rate limiting, gain granular token visibility, and leverage real-time analytics to govern your platform effectively. Whether you’re scaling for peak academic seasons or integrating complex AI workflows, this session provides the infrastructure blueprint you need.  
    
  [Register Now](https://goo.gle/4yqrKm0)
* **Scaling AI Agents: Treat prompts like software artifacts**As AI agents move into production, monolithic system prompts often result in configuration drift, merge conflicts, and silent runtime failures. The solution is adopting a *Prompts-as-Code* architecture. By breaking prompts into modular skill files and using a build-time transpiler, engineering teams can introduce dependency resolution, static validation, and CI/CD rigor to their agent's control plane. Stop manually editing massive text files and start building deterministic, reliable agent infrastructure.  
    
  Read more [here](https://developers.googleblog.com/building-scalable-ai-agents-with-modular-prompt-transpilation/).

### Jul 6 - Jul 10

* **Webinar: Introducing Google Cloud NGFW Enterprise advanced malware protection - powered by Palo Alto Networks**Discover the new Cloud NGFW advanced malware sandbox, arriving in preview later this year. Powered by Palo Alto Networks Advanced Wildfire, it leverages data from 70,000+ customers to help defeat advanced malware. Join us on July 16 at 11 AM EDT to learn how to build a resilient, zero-trust cloud infrastructure that protects your apps and data, wherever they reside.  
    
  [Register for the webinar now](https://www.brighttalk.com/webcast/18282/668861?utm_source=GCBlog)
* **Safely run AI-generated code in Cloud Run sandboxes**Cloud Run sandboxes, now in public preview, are lightweight, isolated execution boundaries that you can spawn near-instantly **within your existing Cloud Run service instances**.  
    
  Whether you need to let an LLM run a dynamically generated Python script to calculate business margins or spin up a headless browser to perform web research, Cloud Run sandboxes give you a secure, isolated sandbox to run these tasks without leaving your serverless environment.  
    
  [Read the blog](https://cloud.google.com/blog/topics/developers-practitioners/google-cloud-run-sandboxes-are-in-public-preview) to learn more and get started today.
* **Australia API Horizon: Scaling Enterprise Governed AI Agents**The transition from AI chatbots to autonomous agents is the most critical integration point for your business. Join Google Cloud at our upcoming events to explore exclusive deep-dive sessions on architecting for the agentic era.  
    
  Discover how to use Apigee as an intelligent AI Gateway to govern, secure, and scale high-performance architectures. You will learn to seamlessly build AI tools from your existing APIs and maintain control over your entire ecosystem.  
    
  Join us in your preferred city:
  + [**Sydney:** July 28, 2026, at Google Sydney, One Darling Island.](https://goo.gle/4voh18S)
  + [**Canberra:** July 29, 2026, at Hotel Realm.](https://goo.gle/4h2x0FS)
  + [**Melbourne:** August 4, 2026, at Google Melbourne.](https://goo.gle/4yisb1F)
* **Build highly available, multi-region services on Cloud Run**Maintaining uptime for business-critical applications just got a lot easier on Cloud Run. Service health, now Generally Available, automates cross-region failover by leveraging readiness probes for instance-level health checks with a simple, two-click setup. You can configure service health with global external Application Load Balancers for public-facing applications or cross-region internal Application Load Balancers for private networking traffic.  
    
  [Learn how to configure service health for Cloud Run.](https://cloud.google.com/run/docs/configuring/configure-service-health)
* **Report: 83% of organizations need infrastructure upgrades for agentic AI**The shift from conversational bots to autonomous agents is breaking legacy systems. Our new *State of AI Infrastructure* report details how engineering leaders are adapting to these massive new workloads. To eliminate inference bottlenecks, control hidden scaling costs, and manage agent sprawl, the industry is rapidly moving toward fluid compute, centralized governance, and unified, co-designed architectures.  
    
  [Explore our key infrastructure insights](https://cloud.google.com/blog/products/compute/state-of-ai-infrastructure-report-overview?e=48754805)
* **Stop tinkering, start scaling: the industrialized AI Playbook**Did you know that only 5% of custom AI investments actually return measurable business value? The problem isn’t the technology—it’s how organizations are wired to run it.  
    
  In this compelling read, Google Cloud Consulting breaks down the operational blueprint that bridges the stark gap between "cool tech experiments" and real, P&L-impacting enterprise ROI.  
    
  [Read the full article on Medium](https://www.google.com/url?q=https%3A%2F%2Fmedium.com%2F%40kjouannigot_73547%2Fscaling-trusted-ai-google-cloud-insights-to-capture-enterprise-roi-aa6c9b308adb)
* **AI Agent Clinic: Slashing App Latency by 80%**Prototyping an AI agent is easy, but scaling for live traffic presents unique challenges. In the latest AI Agent Clinic, our technical experts partner with a developer to optimize PlaybackIQ, a live football analysis agent. This session demonstrates how to use OpenTelemetry to trace bottlenecks in the Gemini Enterprise Agent Platform and deploy to Cloud Run for high-concurrency scaling, achieving an 80% reduction in response time. Learn production-grade debugging strategies to optimize your own LLM applications.  
    
  [Watch the 60-minute teardown](https://www.google.com/search?q=https://youtu.be/G7olcqETSn8)

### Jun 29 - Jul 3

* **Claude Sonnet 5, Anthropic’s latest model, is now available on Agent Platform**.   
  This addition serves as a drop-in replacement for Sonnet 4.6, giving organizations expanded choice for task completion across enterprise workflows. It features enhanced reasoning, cleaner code generation, and computer use capabilities for desktop and browser workflows.  
    
  By continuing to rapidly bring frontier models to our platform, Google Cloud offers an uncompromised choice of the industry's best technology to build, test, and scale enterprise-grade AI.  
    
  [*Get started today.*](https://console.cloud.google.com/agent-platform/publishers/anthropic/model-garden/claude-sonnet-5?hl=en)
* **Automate your AI governance with Apigee and YAML**Manual API gateway configurations can quickly slow down your AI engineering velocity. Join the Apigee community on Thursday, July 16, to discover an automated, declarative blueprint for model garden management. Learn how a simple, repeatable YAML pattern lets your AI practitioners instantly spin up secure, policy-backed enterprise configurations  without friction. Bring your questions and connect during our live Q&A session. 

  [**Register for the July 16 Community TechTalk**](https://goo.gle/4y4j44A)
* **Build next-generation AI portals for autonomous agents**Standard developer portals were designed for human developers to subscribe to static APIs. Today, autonomous agents, LLM toolkits, and dynamic runtimes demand a central nervous system for governance. Join our technical deep dive on Thursday, July 23, to explore Apigee's new AI Portals solution. You will see exactly how to deploy full-service, MCP powered hubs to safely manage enterprise self-service for models, tools, and agents. 

  [**Register for the July 23 Community TechTalk**](https://goo.gle/4y4j44A)
* **Protect your infrastructure from advanced cyberattacks at the API layer (Presented in Portuguese)**In an era of increasingly sophisticated threats, relying solely on traditional firewalls leaves critical data gaps. Join our technical community TechTalk on Thursday, July 30—conducted in Portuguese—to learn how to proactively mitigate risks directly at the gateway layer. This session demonstrates how to configure and govern essential Apigee security policies to build a robust line of defense, ensuring maximum availability and complete integrity for your enterprise microservices.   
    
  [**Register for the July 30 Portuguese Community TechTalk**](https://goo.gle/4y4j44A)

### Jun 22 - Jun 26

* **Accelerate TPU model loading while saving RAM on GKE.**Large model cold starts often stall scaling and leave high-value TPUs idle. The open-source **Run:ai Model Streamer** now natively supports TPUs with Google Cloud Storage in[**TPU vLLM 0.18.0**.](https://github.com/vllm-project/tpu-inference) This integration accelerates inference pipelines on GKE by streaming tensors directly into CPU memory, bypassing local disk bottlenecks and the "double-buffering" trap. In benchmarks, loading a 480B parameter model was **over 2x faster** while cutting peak host memory usage by half. [**Read the full guide and get started today**](https://discuss.google.dev/t/accelerate-tpu-model-loading-while-saving-ram-on-gke/374835).
* **Stop Training Blind: Scaling AI with the New OpenTelemetry-Based TPU AI Telemetry Collector Agent**Google Cloud’s new AI Telemetry Collector agent standardizes TPU monitoring using OpenTelemetry. It optimizes enterprise ML workloads by identifying silent failures and providing zero-cost operational metrics without draining host CPU cycles. The agent seamlessly routes telemetry to Google Cloud Monitoring or Prometheus and custom Grafana setups. Pre-installed on Google-optimized Ubuntu images or available via Docker, it tracks memory, network latency, and core utilization to maximize multi-node training efficiency.  
    
  You can read more of this capability by clicking this [link](https://discuss.google.dev/t/stop-training-blind-scaling-ai-with-the-new-opentelemetry-based-tpu-ai-telemetry-collector-agent/375210).

### Jun 15 - Jun 19

* **Join us for a deep dive into agentic AI control with AppyThings**Your integrations aren’t failing—they are evolving. When users interact with AI agents, they no longer arrive directly at your site, resulting in experiences stripped of your context, expertise, and intended experience. Join us on Thursday, June 25, for a community tech talk in partnership with AppyThings to learn how to solve this new gateway challenge. We will explore how MTN laid an integration foundation with the Model Context Protocol (MCP) to deliver accurate, consistent experiences. Our technical experts will demonstrate how to leverage Apigee as a centralized tools management solution to govern agent access.   
    
  [**Register for the session**](https://goo.gle/3Sfle0y)
* **Optimize Spot VM Deployments with Capacity Advisor for Spot, Now in Public Preview**Google Compute Engine has launched **Capacity Advisor for Spot** to Public Preview, now open to all customers. This tool turns Spot capacity discovery into a data-driven process by providing real-time deployment recommendations to maximize obtainability and minimize preemption risks. Query the [**Capacity Advisor API**](https://docs.cloud.google.com/compute/docs/instances/view-vm-availability) for obtainability and minimum estimated uptimes, or use the new [**Console UI**](https://console.cloud.google.com/compute/capacityAdvisor) featuring a global availability map, spot price lookups, and historical preemption rate trends to visually find the most cost-efficient compute capacity.  
    
  [Get started today](https://docs.cloud.google.com/compute/docs/instances/view-vm-availability) to start optimizing your Spot VM deployments!
* **Build a multi-tenant agentic AI system**When scaling generative AI across different business units, your teams need specialized AI agents with unique operational rules and tools. Our new reference architecture helps you build a centralized multi-tenant platform to prevent fragmented silos, eliminate data exposure risks, and maintain unified compliance. Read the guide to [design and deploy a multi-tenant agentic AI system](https://docs.cloud.google.com/architecture/multi-tenant-agentic-ai-system) in Google Cloud.
* **How to Configure Gemini Enterprise to Connect to a Custom MCP Server**The Gemini Enterprise MCP Connector was a big announcement at Google Cloud Next because it introduces the ability to connect Gemini Enterprise to MCP servers. This blog [post](https://medium.com/google-cloud/how-to-configure-gemini-enterprise-to-connect-to-a-custom-mcp-server-2e28adc96420) provides a step-by-step guide on how to configure your first Custom MCP Server connector using the Google Maps Ground Lite MCP server as an example. Once you understand this flow, you can configure multiple MCP servers with Gemini Enterprise to bring all the context you need.

### Jun 8 - Jun 12

* **Simplify Multi-Cloud Planning with Cloud Location Finder, now Generally Available**   
  Cloud Location Finder provides up-to-date data on public regions, zones, and Google Distributed Cloud Connected locations across Google Cloud, AWS, Azure, and OCI. You can now programmatically discover locations based on provider, proximity, territory, and carbon footprint to optimize your global infrastructure strategy for performance, compliance, and sustainability.   
    
  [Get started for free today](https://cloud.google.com/location-finder/docs)

### Jun 1 - Jun 5

* **Modeling the physical world with BigQuery Graph**  
  Managing complex supply chains requires more than just spreadsheets; it requires a digital replica of the physical world. In this [post](https://cloud.google.com/blog/products/data-analytics/modeling-a-digital-twin-using-bigquery-graph), Guru Rangavittal and Candice Chen explore how BigQuery Graph enables organizations to build a digital twin by turning physical assets into an interconnected map of nodes and edges. By moving beyond traditional relational databases, businesses gain real-time clarity into operations—from executing surgical ingredient recalls to analyzing weather-driven logistics risks. Discover how BigQuery Graph transforms reactive firefighting into proactive, precision modeling, allowing you to see critical connections in seconds and future-proof your supply chain.
* **Apigee for AI: Govern LLMs and MCP Servers (Presented in Spanish)**Learn how to securely transition your AI initiatives from experimental prototypes to enterprise-ready deployments. Join Luis Cuellar on June 18 for a technical deep dive (presented in Spanish) exploring Apigee’s latest AI gateway capabilities. Discover how to centralize governance over Model Context Protocol (MCP) servers, protect Large Language Models (LLMs) with robust API gateway security policies, and manage token-based quotas.  
    
  [**Register for the June 18 Spanish Community TechTalk**](https://goo.gle/4dyC2Ie)

### May 25 - May 29

* **[Anthropic’s Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) is now available on [Gemini Enterprise Agent Platform](https://console.cloud.google.com/vertex-ai/publishers/anthropic/model-garden/claude-opus-4-8)****.** As we continue to expand our platform's model offerings, this addition gives organizations more options for handling complex, multi-stage enterprise workflows. Claude Opus 4.8 brings strong capabilities in agentic coding, allowing developers to manage extensive refactors and tracking dependencies over extended sessions.
* **API Horizon Munich July 6, 2026: Orchestrating the Next Era of AI and APIs**Master the orchestration of next-gen AI and digital ecosystems. Join Google Cloud experts and DACH tech leaders on July 6 for an exclusive look at the Apigee roadmap, Agent Management, and Model Context Protocol (MCP). Gain real-world insights and connect with the regional integration community. **[Register now](https://goo.gle/4dTxQmo)**
* **Securing AI Agents: The Extended Agent Gateway Pattern**Learn how to prevent autonomous AI agents from invoking unauthorized APIs. Join Apigee Specialist Joel Gauci on June 4 for a technical deep dive into the Extended Agent Gateway pattern. This session covers enforcing Fine-Grained Authorization (FGA), implementing secure token exchange, and establishing Model Context Protocol (MCP) governance at the API gateway layer to protect enterprise backend services.  
    
  [**Register for the June 4 Community TechTalk**](https://goo.gle/4fbAsxg)
* **API-to-Agent Security: Exposing REST APIs to Gemini Enterprise via MCP**Connect Gemini Enterprise agents to core data without creating security hazards. Join Google Cloud Specialist Nigel Walters on June 11 to learn how to instantly transform legacy REST APIs into secure Model Context Protocol (MCP) servers. We’ll cover how to safely register tools with Gemini while enforcing gateway-level guardrails like rate limiting and access control policies.  
    
  [**Register for the June 11 Community TechTalk**](https://goo.gle/4nVyjIr)

### May 18 - May 22

* **Chinese Webinar | June 4: AI Command and Control**As AI agents move from experimental pilots to core enterprise functions, governance has become a critical next step. Join Google Cloud on June 4th at 10:00 AM (Beijing Time) to learn how to build a secure AI management layer architecture. We'll explore how to develop governed MCP (Model Context Protocol) endpoints, manage tool access to enterprise data, and leverage robust audit logs to operationalize AI. This session also includes a practical demonstration of these governance frameworks on Google Cloud.  
    
  [Register here](https://goo.gle/4dx4Lf5)
* **GCP Announces New Features to Benchmark and Optimize LLMs for On-Device Use Cases**Deploying fine-tuned LLMs from GCP to edge devices like smartphones is complex due to fragmented hardware. Google AI Edge Portal bridges this gap, giving GCP developers the ability to test AI performance on 120+ Android devices, representing the full diversity of high, medium, and low tier smartphones on the market today. This week at I/O, we announced brand new [capabilities](https://cloud.google.com/blog/products/ai-machine-learning/benchmark-llms-on-device-with-ai-edge-portal) to benchmark and debug LLM performance across these devices. [Sign-up](https://docs.google.com/forms/d/e/1FAIpQLSfTcGPycQve8TLAsfH46pBlXBZe9FrgJAClwbF7DeL1LgVn4Q/viewform) to utilize these new features in private preview today.

### May 11 - May 15

* **Build Your AI & MCP Control Tower for Universal Governance**Master the future of agentic security with Apigee. Join our Community TechTalk on May 21 to discover how Apigee serves as a central "Control Tower" for the Model Context Protocol (MCP). We will explore how new JSON-RPC tool authorization enables fine-grained access policies across your organization, ensuring secure and scalable AI deployments. Whether managing internal tools or external users, learn to govern your agentic ecosystem with absolute precision. This session is designed for global coverage across EMEA and AMER regions.  
    
  [Register for the May 21 Community TechTalk](https://goo.gle/4u9slWF)

### Apr 27 - May 1

* **Master Your Launch: The Apigee Production Go-Live Checklist**Ensure a secure launch with the Apigee production guide. Join Nicola Cardace on May 28 to explore security guardrails, including IAM roles, mTLS configurations, and encrypted KVM migrations. Scheduled at 11 AM EDT / 5 PM CEST to support EMEA and AMER teams, this TechTalk provides the technical roadmap you need to flip the switch with absolute confidence.  
    
  **[Register for the May 28 Community TechTalk](https://goo.gle/4elMCTI)**
* **Transforming APIs into Governed Agentic Tools on the Google Cloud Agentic Platform**Turn your APIs into secure, governed agentic tools on the Google Cloud Agentic Platform. Join Specialist Christophe Lalevée on May 7 for a technical deep dive into AI productization. Scheduled at 5 PM CEST / 11 AM EDT to maximize coverage for developers across EMEA and AMER, this session explores the integration and governance frameworks required to scale enterprise-ready AI with confidence.

  [Register for the May 7 Community TechTalk](https://goo.gle/3PfWm7M)
* [Fractional G4 VMs](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#g4-machine-types) are Generaly Available, providing a highly efficient and cost-effective entry point for AI and graphics workloads. These new configurations, using NVIDIA virtual GPU (vGPU) technology, allow you to leverage the power of the NVIDIA RTX PRO 6000 Blackwell Server Edition GPUs in flexible, smaller increments, so you can right-size your infrastructure to match the specific demands of your applications. By providing more granular access to advanced hardware, fractional G4 VMs let you optimize resource allocation and reduce overhead without sacrificing performance. You can now select from additional GPU slice sizes for your specific needs:
  + **1/2 GPU:** Ideal for more intensive tasks such as LLM inference, robotics sensor simulation, and high-fidelity 3D rendering.
  + **1/4 GPU:** Optimized for mainstream workloads, including mid-range creative design, video transcoding, and real-time data visualization.
  + **1/8 GPU:** Great for lightweight applications such as remote desktops, productivity tools, and entry-level streaming services.
* Transitioning AI from a sandbox prototype to an enterprise-grade system is a major hurdle. A monolithic script won't suffice for widespread deployment. To achieve true scale and reliability with Gemini, organizations must adopt service-oriented micro-agent architectures, establish Zero-Trust security, and implement rigorous EvalOps. Master the "Agentic Maturity Ladder" to ensure your AI & Agentic solutions are robust, secure, and ready for the real world.

  [Watch the deep dive](https://lnkd.in/gHBH8cTv) and [read the developer blog](https://discuss.google.dev/t/beyond-the-prototype-scaling-production-grade-agents-with-gemini/356140) to learn more.
* **ML Development in VS Code with Google Cloud Power: Workbench Extension Now Available**Data scientists and developers can now combine the local productivity of VS Code with the scalable infrastructure of Google Cloud. The new Google Cloud Workbench Notebooks extension allows you to connect to and run notebooks on managed cloud environments directly within your local IDE. This integration streamlines the ML lifecycle by eliminating context switching and providing high-performance compute for complex workloads in a familiar interface. As part of our commitment to the developer ecosystem, the extension is fully open-sourced to support community-driven innovation.
  + **Install from Marketplace:** [GoogleCloudTools.workbench-notebooks](https://marketplace.visualstudio.com/items?itemName=GoogleCloudTools.workbench-notebooks)
  + **Contribute on GitHub:** [colab-enterprise-vscode](https://github.com/GoogleCloudPlatform/colab-enterprise-vscode)

### Apr 20 - Apr 24

* **Announcing the 2026 Google Cloud Partners of the Year**Google Cloud is honored to celebrate the winners of the 2026 Partner of the Year awards! These awards recognize an exceptional group of partners across AI, Security, Infrastructure, and more, who have demonstrated a commitment to customer success. From global system integrators to specialized startups, these winners are leveraging the power of Google Cloud to solve complex challenges and drive digital transformation worldwide. Join us in congratulating these organizations for their innovation, collaboration, and impactful results over the past year.  
    
  See the [2026 Partner Award winners](https://cloud.google.com/blog/topics/partners/2026-partners-of-the-year-winners-next26)

### Apr 13 - Apr 17

* We're excited to announce the **Public Preview of Datastream’s metadata integration with Knowledge Catalog**. This is the first step in our vision to provide a centralized, "single pane of glass" for all Datastream assets. The enhancement automatically synchronizes Streams, Connection Profiles, and Private Connections, eliminating data silos. It enhances discoverability, allowing you to search for Datastream assets using the same interface as BigQuery tables. Centralized governance is also provided, making your real-time data estate more transparent and easier to manage.
* **Upgrading Apigee OPDK to 4.53 with OS Modernization**Modernize your infrastructure using Google’s official, sequential upgrade path. Our Technical expert, Rakesh Talanki outlines how to upgrade Apigee OPDK to v4.53 while migrating to a supported OS (RHEL 8.x/9.x). This guide covers the "build-out" methodology, including multi-data center syncing, to ensure a stable, zero-downtime transition  
    
  [Read the guide](https://goo.gle/3Oa8uqy)
* **Cloud Run Worker Pools and CREMA: Powering Serverless AI at Scale**Google Cloud has announced the General Availability of **Cloud Run worker pools**, a new resource type designed specifically for pull-based, non-HTTP workloads. Unlike traditional Cloud Run services that scale based on request traffic, worker pools provide an "always-on" environment for background tasks like processing message queues or running large-scale AI inference. To support this, Google Cloud also open-sourced the **Cloud Run External Metrics Autoscaler (CREMA)**. Built on KEDA, CREMA enables queue-aware autoscaling for worker pools, allowing them to dynamically scale based on external signals like Pub/Sub backlog or Kafka lag.
* **Apigee Model Context Protocol (MCP) now Generally Available**Expose enterprise APIs as MCP tools for agentic AI applications with the General Availability of MCP in Apigee. This update allows developers to transform APIs into AI-ready tools using OpenAPI Specifications, removing the need for local MCP servers or additional infrastructure. With managed endpoints and semantic search in API hub, you can now provide AI agents with secure, governed access to enterprise data at scale.  
    
  [*Explore the MCP overview*](https://goo.gle/3QfoEQ4)

### Apr 6 - Apr 10

* **Community TechTalk: Powering Retail Agents with ADK, UCP & Apigee X**Move beyond basic chatbots to secure, transactional AI experiences. Join our Community TechTalk on April 16 to learn how Apigee X and Gemini build a "Trust Layer" for AI shopping assistants using UCP standards. We’ll demonstrate how to block prompt injections with Model Armor and implement cost governance via token limits to secure the path from discovery to purchase.  
    
  [Register for the TechTalk](https://goo.gle/41ocUgq)
* **Implement multimodal capabilities in your AI agents**Explore three new reference architectures for building sophisticated multi-agent AI systems that can process and analyze multimodal data. To analyze disparate multimodal data and produce a high-confidence classification, see [Classify multimodal data](https://docs.cloud.google.com/architecture/agentic-ai-classify-multimodal-data). To create a fluid conversational AI that processes audio and video streams in real time, see [Enable live bidirectional multimodal streaming](https://docs.cloud.google.com/architecture/agentic-ai-bidirectional-multimodal-streaming). To consolidate fragmented multimodal data into a searchable knowledge graph, see [Multimodal GraphRAG resource orchestration](https://docs.cloud.google.com/architecture/agentic-ai-multimodal-graph-rag-resource-orchestration).
* **Automate SecOps workflows with an agentic AI system**To accelerate incident response and reduce manual toil for your security team, you need a system that can automate remediation playbooks. Our new reference architecture helps you build an AI agent that orchestrates complex triage and investigation workflows across disparate security tools, such as SIEM, CSPM, and EDR, from a single interface. See the full guide to [orchestrate security operations workflows](https://docs.cloud.google.com/architecture/agentic-ai-orchestrate-security-ops-workflows).

### Mar 30 - Apr 3

* **ASEAN Webinar | April 30: Mastering Agentic Governance at Scale with GCP**As AI agents move from experimental pilots to core enterprise functions, governance is the critical next step. Join Google Cloud experts **Shilpi Puri & Wely Lau** for a **webinar** on **April 30th at 11:00 AM SGT** to learn how to architect a secure AI Management layer. We’ll explore developing governed MCP endpoints, managing tool access to enterprise data, and operationalizing AI with robust audit logs. The session includes a live demo of these frameworks in action on Google Cloud.  
    
  [**RSVP here.**](https://goo.gle/47FX1Wn)

### Mar 23 - Mar 27

* **Turn your API sprawl into an agent-ready catalog**As organizations scale, APIs often become scattered across multiple gateways, creating "blind spots" that hinder AI adoption. To solve this, we’ve introduced two new capabilities for Apigee API hub: a new integration with API Gateway to automatically centralize API metadata into a single control plane, and a specification boost add-on (now in public preview). This add-on uses AI to enhance your API documentation with the precise examples and error codes that AI agents need to function reliably.  
    
  [Read the full blog post to get started.](https://goo.gle/47dEYqc)
* **Webinar | April 16: AI Command & Control**As AI agents move from experimental pilots to core enterprise functions, governance is the critical next step. Join Google Cloud expert Satyam Maloo for a webinar on April 16th at 11:00 AM IST to learn how to architect a secure AI Management layer. We’ll explore developing governed MCP endpoints, managing tool access to enterprise data, and operationalizing AI with robust audit logs. The session includes a live demo of these frameworks in action on Google Cloud.  
    
  [RSVP here.](https://goo.gle/4t43Vg4)
* **Modernizing and Decoupling Event Ingestion with Apigee**In modern cloud-native architectures, decoupling producers from consumers is critical for building resilient systems. While Google Cloud Pub/Sub provides a scalable backbone, exposing it directly to external clients can introduce security and management overhead. This new guide explores how to leverage Apigee as an intelligent HTTP ingestion point. Learn how to handle security, mediation, and traffic control before messages reach your internal bus using the PublishMessage policy or Pub/Sub API.  
    
  [Read the full guide.](https://goo.gle/3POgsWF)

### Mar 16 - Mar 20

* **Gemini-powered Assistant in BigQuery Studio Gets Context-Aware Upgrades**The Gemini-powered assistant in BigQuery Studio has been transformed into a fully context-aware analytics partner, supporting your entire data lifecycle. The new capabilities include intelligent resource discovery, which uses Dataplex Universal Catalog search to find resources across projects and deep dive into metadata using natural language. You can now automate tasks, such as scheduling production-grade queries directly through the chat interface, and instantly troubleshoot long-running or failed jobs with root cause analysis and cost control auditing.  
    
  [Explore](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist) the full range of what the assistant can do.

### Mar 9 - Mar 13

* **Want to use Gemini to develop code and don't know where to start?**  
  This [article](https://medium.com/google-cloud/supercharge-your-spark-development-with-gemini-1540f1cb47d4) includes a couple of examples of developing code with Gemini prompts; it identified changes that were needed to be made to get the code working. The article also refers to other examples that are available on github.

### Mar 2 - Mar 6

* **Introducing Gemini 3.1 Flash-Lite, our fastest and most cost-efficient Gemini 3 series model.** Built for high-volume developer workloads at scale, 3.1 Flash-Lite delivers high quality for its price and model tier. Gemini 3.1 Flash-Lite can tackle tasks at scale, like high-volume translation and content moderation, where cost is a priority. And it can also handle more complex workloads where more in-depth reasoning is needed, like generating user interfaces and dashboards, creating simulations or following instructions.

  Starting today, 3.1 Flash-Lite is rolling out in preview to enterprises via [Vertex AI](https://console.cloud.google.com/vertex-ai/studio/multimodal?mode=prompt&model=gemini-3.1-flash-lite-preview) and developers via the Gemini API in [Google AI Studio](https://aistudio.google.com/prompts/new_chat?model=gemini-3.1-flash-lite-preview).
* **TechTalk: Implementing Device Authorization Grant (RFC 8628) for Apigee**  
  Learn how to authorize "headless" devices like Smart TVs or AI agents that lack keyboards and browsers. Join our Community TechTalk on March 19 (5PM CET / 12PM EDT) to go under the hood of Apigee X/Hybrid. We’ll cover the real-world mechanics of state management, polling, and human-in-the-loop security patterns for devices and autonomous agents.

  [Register for the TechTalk](https://goo.gle/4r6o6Zi)

### Feb 23 - Feb 27

* **Pro-level image generation gets faster and more accessible with Nano Banana 2**Nano Banana 2 is our state-of-the-art image generation and editing model. It delivers Pro-level image generation and editing at the speed you expect from Flash — making the quality, reasoning, and world knowledge you loved about Nano Banana Pro more accessible. Learn more about the model [here](https://blog.google/innovation-and-ai/technology/ai/nano-banana-2).

* **The Intelligent Path to Compliance: Transforming Regulatory QC with Google Cloud**Reducing "Refuse to File" (RTF) risks and submission cycle times is critical for life sciences leaders. Google Cloud’s Regulatory Submission Semantic QC Auditor leverages Gemini and RAG architecture to transform Quality Control from a manual burden into an active, intelligent workflow.

  By automating semantic cross-referencing, narrative coherence checks, and dynamic guidance-based auditing, this solution ensures rigorous accuracy and auditability. Operating within a secure GxP-ready environment, it empowers teams to detect subtle inconsistencies and generate remediation plans without sacrificing data privacy.   
    
  [Learn more](https://discuss.google.dev/t/the-intelligent-path-to-compliance-transforming-regulatory-quality-control-with-google-cloud/335276).
* Stop typing, start interacting! **The Gemini Live Agent Challenge is here**. Build immersive agents that can help you see, hear, and speak using Gemini and Google Cloud. Compete for your share of $80,000+ in prizes and a trip to Google Cloud Next '26!  
    
  Submissions are open from February 16, 2026 to March 16, 2026. Learn more and register at [geminiliveagentchallenge.devpost.com](http://geminiliveagentchallenge.devpost.com/)

### Feb 9 - Feb 13

* **Introducing Gemini 3.1 Pro on Google Cloud.**

  3.1 Pro is a noticeably smarter, more capable baseline for complex problem-solving. We’re shipping 3.1 Pro at scale, building upon our [goal](https://cloud.google.com/blog/products/ai-machine-learning/gemini-3-is-available-for-enterprise?e=48754805) to help you transform your business for the agentic future. Learn more about the model’s capabilities [here](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro). Gemini 3.1 Pro is available starting today in preview in [Vertex AI](https://cloud.google.com/vertex-ai?e=48754805) and [Gemini Enterprise](https://cloud.google.com/gemini-enterprise?e=48754805). Developers can access the model in preview via the Gemini API in [Google AI Studio](https://aistudio.google.com/prompts/new_chat?model=gemini-3.1-pro-preview), [Android Studio](https://developer.android.com/studio), [Google Antigravity](https://antigravity.google/blog/gemini-3-1-in-google-antigravity), and [Gemini CLI](https://geminicli.com/).
* **Automate Storage Compatibility with GKE Dynamic Default Storage Classes**Managing storage across mixed-generation VM clusters in GKE just got easier. With the new **Dynamic Default Storage Class**, Google Kubernetes Engine automatically selects between Persistent Disk (PD) and Hyperdisk based on a node's specific hardware compatibility. This abstraction eliminates the need for complex scheduling rules and manual pairing, ensuring your volumes "just work" regardless of the underlying infrastructure. By defining both variants in a single class, you reduce operational overhead while maintaining peak performance and cost-efficiency across your entire cluster.  
    
  [Explore automated disk type selection](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/hyperdisk#automated_disk_type_selection)
* **Community TechTalk: AI-Powered Apigee Development with strofa.io****Join the Apigee community on February 26** for a deep dive into [strofa.io](https://www.google.com/search?q=http://strofa.io). Guest speaker Denis Kalitviansky will demonstrate how this new AI-powered tool automates and orchestrates Apigee development, from local emulators to large-scale hybrid environments. Discover how to scale your API management and streamline team collaboration using the latest in AI-driven automation.

  [Register now to reserve your spot.](https://goo.gle/3Oerns3)

### Jan 26 - Jan 30

* **Simplify API Governance with Native OpenAPI v3 Support**Eliminate integration debt and accelerate deployment velocity with the General Availability of OpenAPI v3 (OASv3) support for API Gateway and Cloud Endpoints. You no longer need to downgrade modern specifications to OASv2. Instead, you can now define API contracts and enforce critical policies—including telemetry, quotas, and security—using native Google-specific extensions directly within your OASv3 files. This update ensures your APIs are secure by design while remaining fully compatible with the modern developer ecosystem and Google Cloud’s AI services.  
    
  [Get started with OpenAPI v3 on API Gateway and Cloud Endpoints.](https://goo.gle/49Wx58Z)

* **Accelerate API Testing with the New Open Source API Tester**Start validating your APIs with API Tester, a simple, YAML-based Test Driven Development (TDD) framework. Designed for the Apigee community, this tool allows you to write human-readable tests, run them instantly via a web client or CLI, and perform deep unit testing on Apigee proxies. With native support for JSONPath assertions and Apigee shared flows, you can verify everything from payload data to internal variables like `proxy.basepath` without leaving your terminal.  
    
  [Explore the API Tester guide and start testing your proxies today.](https://goo.gle/4q5WDGK)
* **Secure Sensitive Data with Kubernetes Secrets in Apigee hybrid**Enhance security in Apigee hybrid by accessing Kubernetes Secrets directly within your API proxies. This hybrid-exclusive feature keeps sensitive credentials within your cluster boundary and prevents replication to the management plane. It supports strict separation of duties: operators manage secrets via `kubectl`, while developers reference them as secure flow variables—ideal for high-compliance and GitOps workflows.  
    
  [Implement Kubernetes Secrets in your hybrid proxies.](https://goo.gle/4qEVffo)
* **See the Console in a Whole New Light: Dark Mode is Now Generally Available in Google Cloud**Elevate your cloud management workflow with Dark Mode, now generally available in the Google Cloud console. We have delivered a modern, cohesive, and accessible experience reimagined for maximum comfort and productivity—especially during extended working hours and low-light environments. Dark Mode can be enabled automatically based on your operating system's preference, or manually through the Settings  -> Appearance menu.  
    
  [Switch to Dark Mode today to enjoy a modern, comfortable, and productive environment!](https://docs.cloud.google.com/docs/get-started/console-appearance)
* **Apigee X Networking: PSC or VPC Peering?**Deciding how to connect Apigee X? Watch this video to compare Private Service Connect and VPC Peering. We break down northbound and southbound routing, IP consumption, and how to reach targets on-prem or in the cloud. Learn to simplify your architecture and avoid common networking "gotchas" for a smoother deployment.  
    
  [Watch the video.](https://goo.gle/4bWBGdV)

### Jan 19 - Jan 23

* **Bridge the Gap: Excel-to-API Conversion in Apigee Portals**Give your customers more ways to connect! This new article by Tyler Ayers explores how to extend the Apigee Integrated Portal to support direct Excel file uploads. By leveraging SheetJS and custom portal scripts, you can enable users to upload spreadsheets, preview data, and submit it directly to your APIs, all without writing a single line of integration code themselves. It’s a powerful way to simplify onboarding for those who aren't yet API-ready.  
    
  [Learn how to build it](https://goo.gle/3Nq3Pjo).
* **Elevate your applications with Firestore’s new advanced query engine**We have fundamentally reimagined Firestore with pipeline operations for Enterprise edition. Experience a powerful new engine featuring over a hundred new query features, index-less queries, new index types, and observability tooling to improve query performance. Seamlessly migrate using built-in tools and leverage Firestore’s existing differentiated serverless foundation, virtually unlimited scale, and industry-leading SLA. Join a community of 600K developers to craft expressive applications that maximize the benefits of rich queryability, real-time listen queries, robust offline caching, and cutting-edge AI-assistive coding integrations.  
    
  [Learn more about Firestore pipeline operations.](https://cloud.google.com/blog/products/data-analytics/new-firestore-query-engine-enables-pipelines?e=48754805)
