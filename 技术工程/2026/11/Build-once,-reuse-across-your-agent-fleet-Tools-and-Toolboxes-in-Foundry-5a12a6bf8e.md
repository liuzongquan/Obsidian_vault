---
title: "Build once, reuse across your agent fleet: Tools and Toolboxes in Foundry"
source: "Microsoft for Developers"
category: "技术工程"
score: 81
published: "2026-11-19T01:00:18+08:00"
link: "https://devblogs.microsoft.com/foundry/build-once-reuse-across-your-agent-fleet-tools-and-toolboxes-in-foundry"
tags: ["Toolbox", "MCP", "技能复用"]
---

# Build once, reuse across your agent fleet: Tools and Toolboxes in Foundry

Foundry推出Toolboxes，把工具、技能集中版本化并通过单一MCP端点复用于多个Agent，新增Skills CRUD与Web Search等能力。

[阅读原文](https://devblogs.microsoft.com/foundry/build-once-reuse-across-your-agent-fleet-tools-and-toolboxes-in-foundry)

## 内容

Connecting one tool to one agent is not hard. The challenge is managing a useful set of tools and agentic capabilities across a fleet of production agents at scale. Every new agent shouldn't require you to build the same integrations, copy the same instructions, and troubleshoot the same dependencies. And adding a useful capability shouldn't require a separate rollout in every agent application.
[Toolboxes](https://learn.microsoft.com/azure/foundry/agents/concepts/toolbox-overview) in Microsoft Foundry turn tools, [skills](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/skills), and agents into shared capabilities. Curate and version them in Foundry, expose them through one MCP endpoint, and reuse them across Foundry agents and other MCP-compatible frameworks and runtimes. Toolbox centralizes downstream authentication, so each agent connects to the toolbox instead of managing credentials for every tool. [Tool search in Toolbox](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/tool-search) lets agents discover the tools they need on demand, so the shared catalog can grow without filling the context window with every tool definition.
At Ignite, we are excited to launch the following enhancements:

* **Skills support expanded:** Manage skills with the Skills CRUD API (GA, coming soon), and execute skills in prompt agent via [Shell tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/skills-shell-tool) (preview). Toolbox will also expose skills through the official [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/) for use across compatible agents and frameworks.
* [**Web Search**](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/web-search) **powered by** [**Web IQ**](https://learn.microsoft.com/web-iq/resources/faq)**:** available in prompt agent and coming soon in Toolbox, with AI-native retrieval optimized for grounding quality, speed, and token efficiency.
* [**Fabric IQ**](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/fabric-iq) **enhancement(preview):** Discover 60+ Fabric item types, with latency and tracing improvements for semantic model and data agent integration.
* [**Work IQ**](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/foundry) **enhancement****(****preview****):** The Work IQ API brings together Web IQ and Foundry IQ at Ignite, with Fabric IQ integration to follow.
* [**A2A tool and endpoints**](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent)**:** Orchestrate Foundry and external agents with the generally available A2A tool. A2A endpoints are generally available on prompt agents and in public preview on hosted agents (coming soon).
* **New catalog partners:** Bring Snowflake, MongoDB and Databricks into your agents, from governed analytics to application data.
* [**Toolboxes in GitHub Copilot**](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-vs-code)**:** Install a toolbox in VS Code with one-click setup, sign in with your Microsoft Entra account, and discover and call its tools from Copilot.
* [**Toolbox** **monitor d****ashboard**](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/monitor-toolbox)**:** See adoption, success rates, errors, and consumption across agents using the same toolbox.
* [**Tool policy**](https://learn.microsoft.com/en-us/azure/foundry/control-plane/govern-tools) **(preview):** Use Azure Policy and project configurations to enforce approved-tool configurations across Foundry agents and toolboxes.
* [**Browser automation**](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/browser-automation)**(Generally Available):** Let agents interact with web apps in secure, isolated browser sessions, with full observability, proxies and private network access, human -in the loop and secret management, Captcha and Web Bot Auth handling—all through one tool.
* **[Computer Use](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/computer-use?pivots=python)(Generally Available):** Use the latest OpenAI computer use enabled models (Astra series) and specific tool actions on your target application.

## Customer Story

*"The real value of AI agents comes from giving them the right tools and skills to act on the information around them. In our systems, we have worked with Microsoft to bring Toolboxes and Skills together with our operational data and business systems, enabling our agents to find information, generate insights and support our teams more effectively across daily operations."* From Ahmed AbdulJalil Ebrahim, Manager Digital Innovation & Process Management, Gulf Air

## Build: give agents the context, expertise, and execution they need

A useful toolbox gives agents the capabilities to find information, apply expertise, and take action. Combine Web Search powered by Web IQ for current web information, skills for task-specific expertise, Fabric IQ for business data and semantics, and Work IQ for organizational context through the unified Microsoft IQ endpoint.

### Skills support expanded

Give agents the expertise to do specialized work, from analyzing business data to preparing customer briefings and reviewing documents against company standards. [Skills](https://agentskills.io/) capture the knowledge, guidance, and examples agents need for those tasks, so teams do not have to teach every agent from scratch. The Skills CRUD API general availability is coming soon, making it easier to create, manage, and version skills as business needs evolve.
A prompt agent can use a skill to analyze a spreadsheet, calculate trends, and produce a report in the team's format. This support is now in public preview through the [Shell tool in Toolbox](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/skills-shell-tool?view=foundry&tabs=python). Shell provides the managed environment to load skills and execute required code, so developers can focus on the result instead of setting up execution infrastructure.
Toolbox will make that expertise easier to share through the official [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/). Hosted agent in Foundry and other compatible agents and frameworks will be able to find and use skills alongside the tools that support them.
[![Creating an ops-analysis skill, inspecting its instructions, and adding it to a toolbox.](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-skills.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-skills.gif)

### Web Search: better grounding, powered by Web IQ

General Web Search is now powered by Web IQ, bringing AI-native web grounding to both prompt agent and coming soon in Toolboxes. Web IQ prioritizes relevant, fresh, and authoritative information and returns focused, citation-ready context, helping agents ground their answers in useful evidence and show where it came from.
That gives agents a stronger foundation for work that depends on what is happening now: checking a new service advisory, researching a market shift, or gathering the most up-to-date evidence for a recommendation. Faster retrieval keeps multi-step research moving, while focused results use context more efficiently and leave more room for the agent to reason.
Add Web Search directly to a Foundry agent or share it through a toolbox, with no separate Web IQ connection setup. For searches restricted to specific domains, the existing [Grounding with Bing Custom Search](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/web-search) option continues to apply.
[![Configuring Web Search powered by Web IQ for a shared toolbox.](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-web-search.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-web-search.gif)

### Fabric IQ: turn business context into better agent decisions

Finding the right business context shouldn't be a separate integration project for every agent. Fabric IQ models how your business operates, and the Fabric IQ tool in Foundry connects your agents to that context through Power BI semantic models, ontologies, and Fabric data agents. Now in preview, the tool can discover more than 60 Fabric item types, so developers can see what's already available across their organization. Browse and filter that catalog, then connect the semantic models, ontologies, or data agents your workflow needs.
This helps agents move from "What happened?" to "What does it mean for the business?" An operations agent could identify which processes and customer segments are affected by a spike in checkout failures, using the metric definitions and access permissions already set in Fabric. The business meaning travels with the data instead of being recreated in each agent's instructions.
We're also making existing Power BI semantic model and Fabric data agent integrations faster and easier to debug. Lower latency and clearer query-based tracing help you test and troubleshoot an agent before it goes to production, and end-to-end tracing lets you monitor it once it's live.
[![fabric iq catalog high res 20261118 unblurred image](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/fabric-iq-catalog-high-res-20261118-unblurred.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/fabric-iq-catalog-high-res-20261118-unblurred.gif)

### Work IQ: bring Microsoft IQ into your agent workflows

At Ignite, the Work IQ API provides access to Web IQ and Foundry IQ, available in preview, with Fabric IQ coming next. Developers connect once, then combine organizational and external web context with their own tools, skills, and specialist agents in Foundry. That reduces the separate integrations each agent needs and makes organizational context part of the shared capability set.
Microsoft IQ gives agents more than access to data: it gives them the context to understand the business and what’s currently happening in the world. Through Work IQ, agents can connect knowledge across Microsoft 365 with business and workflow data from Dynamics 365 and Power Apps. Semantic understanding and agent-ready context help them produce grounded answers, reason across sources, and take action without developers having to assemble separate retrieval pipelines. That intelligence is permission-aware, so agents work within what each user is allowed to see and do.

### A2A: connect agents to work together

Solve complex tasks with a team of specialist agents, not a single agent that has to do everything. The A2A tool and A2A endpoints in Foundry Agent Service use the stable 1.0 version of [A2A protocol](https://a2a-protocol.org/latest/specification/). A2A endpoints are generally available on prompt agents and public preview on hosted agents coming soon. Expose an agent's expertise for others to use, or have a Foundry agent delegate work to a Foundry or external A2A-compatible agent. Developers can orchestrate across agents without copying every agent's instructions and integrations into one large agent.
In an incident workflow, an on-call agent can gather operational evidence, ask an agent to assess business impact, and bring the results into one recommendation. An incident-review agent can call that same agent for its analysis. Each team keeps ownership of its domain expertise and release cycle while making that expertise available to other agents. The coordinator defines the task, supplies the context, and decides the next action; Toolbox makes the connected agent reusable across authorized callers.
[![Inspecting the A2A connection experience for a specialist agent.](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-a2a.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-a2a.gif)

### New partners: bring Snowflake, MongoDB, and Databricks into your agents

At Ignite, we're welcoming new partners to the Foundry tools catalog, including [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp), [MongoDB](https://github.com/mongodb-js/mongodb-mcp-server), and [Databricks](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent). Bring agents closer to the data and systems your teams already use, without making every integration a project of its own.
An analytics agent can use Snowflake's governed search, business definitions, and data agents to answer business questions. A developer assistant can explore MongoDB collections and query application data while investigating an issue. The catalog gives teams a common place to discover these capabilities, review each partner's setup and authentication requirements, and choose the integrations that fit their agents.
*"Business intent lives in Microsoft 365, and for many customers, enterprise data lives in Azure Databricks. Genie One in Microsoft Foundry brings governed Databricks intelligence to the agents customers build in Foundry, with the same permissions and business definitions they already trust."* From David Meyer, SVP Products, Databricks
*"Enterprises want to build AI agents where their teams already work, without giving up control of their most valuable data. With the Snowflake MCP Server in Microsoft Foundry, developers can bring Snowflake Cortex Agents and governed enterprise data into the agents they build, with every request governed by the Snowflake permissions customers already rely on. It gives our joint customers the choice to build on their platform of choice and the trust to turn insights into outcomes."* From Pavan Pothukuchi, Head of AI Platform, Snowflake
*“AI agents are only as useful as the data and context they can access. By connecting MongoDB Atlas with Microsoft Foundry, we’re making it easier for developers to build intelligent agents grounded in real-time operational data. This is an important step toward bringing MongoDB’s operational data directly into the AI workflows developers are building with Microsoft.**”* From Ben Cefalo, Chief Product Officer, MongoDB

## Consume: bring your toolbox into GitHub Copilot

As enterprises empower their developers to achieve more with coding agent, toolboxes provide a central hub to curate, consume and manage their agentic capabilities. Toolboxes now offer [one-click setup](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-vs-code) in GitHub Copilot in VS Code. Start on the Toolboxes tab in Foundry and choose Install in VS Code. Confirm the installation in VS Code to add the toolbox's MCP endpoint without copying URLs or editing configuration files.
When authentication is needed, VS Code prompts users to sign in with the Microsoft Entra account they use for Foundry. Copilot connects to the toolbox as that user, preserving their identity rather than relying on a shared toolbox credential. Each underlying tool continues to use its [configured authentication and access controls](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/tool-authentication).
Developers can then ask Copilot to find relevant documentation, investigate an issue, or work with an approved data source. With Tool Search enabled, Copilot discovers the capabilities needed for the task and calls the selected tools on demand. Developers can inspect those searches and tool calls in chat, while platform teams maintain the shared capability set in Foundry.
[![Installing a toolbox from Foundry into VS Code, connecting with a user's Entra account, and calling Web Search from GitHub Copilot.](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-consume-unmasked.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-consume-unmasked.gif)

## Manage: operate shared capabilities with visibility and control

Sharing capabilities should make production easier to operate, not just development faster. Toolbox monitor dashboard and tool policy give platform teams foundations for reuse at scale: visibility into how capabilities perform and clear rules for what developers can configure.

### Monitor dashboard: see what is used, find what needs attention

Shared tools are production dependencies. When multiple agents rely on the same toolbox, an issue in one tool can affect several workflows. Platform teams need a shared view of adoption and reliability to scale reuse without losing sight of what their agents depend on.
For platform owners, that means knowing where to invest, which issues deserve attention, and what drives consumption. For agent developers, it means understanding how the shared tools their application uses are behaving. A common operational view helps both teams prioritize improvements and investigate problems without each team having to assemble its own reporting.
Toolbox monitor dashboard provides that view with call volume, success rates, error trends, active agents, tool selection, skill and A2A usage, and a consumption breakdown. Filter by toolbox version, time range, and agent to see how usage and reliability vary across consumers. Use the dashboard to identify where to focus, then inspect the consuming agent's traces when you need the details of an individual call.
[![ignite26 foundry monitor unmasked image](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-monitor-unmasked.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-monitor-unmasked.gif)

### Tool policy: give developers a clear path to approved capabilities

As an agent fleet grows, reviewing every integration manually slows teams down, while duplicating governance checks in each application makes them harder to keep consistent. Tool policy lets platform teams define the rules centrally and apply them as agents and toolboxes evolve.
[Tool governance with Azure Policy](https://learn.microsoft.com/en-us/azure/foundry/control-plane/govern-tools), in public preview, provides an approved-tools policy for Foundry agents and toolboxes. Administrators specify allowed tool types, MCP endpoints, and MCP connectors. Developers get clear boundaries for choosing capabilities, and platform owners can apply the same configuration requirements across teams.
The policy evaluates configurations when agents and toolboxes are created or updated and when tools are invoked through agents or toolboxes. Start with the Audit effect to identify noncompliant configurations without blocking saves, then use Deny to reject configurations outside the approved set.
[![ignite26 foundry tool policy unmasked image](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-tool-policy-unmasked.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-tool-policy-unmasked.gif)

## Browser Automation: Secure isolated browsers for enterprise agents

Much of the work that keeps a business running still happens in a browser: internal portals, vendor consoles and legacy apps with no API. The **Browser automation tool in Foundry Agent Service powered by Azure Playwright Workspaces** is generally available and gives every Foundry agent a managed browser with the below capabilities.

The Browser automation tool expands the agent builder with MCP tool primitives and action batching, code execution for more efficient and performant agents, plus human-in-the-loop takeover to steer agents through authentication, site glitches. Observability via session recordings is generally available, while private website access through VNet injection is in preview.

At Ignite, additional capabilities in preview are enabled with Browser automation tool - bring your own browser proxy, secret management via Azure Key Vault so that model does not see the secrets, Captcha & Web bot Auth management and state management with profile reuse (coming soon), for your agentic automation workloads.
[![Processing invoices across a browser application and Excel with the Browser Automation tool.](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-browser-automation-animated.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-browser-automation-animated.gif)
Web Bot Auth ([based on IETF draft](https://datatracker.ietf.org/doc/html/draft-meunier-web-bot-auth-architecture)) enables AI agents to cryptographically sign their HTTP requests which can help in verifying the agent's identity for public website research tasks. We are enabling Web Bot Auth for customers through two methods: Customer self-registration OR Microsoft platform registration (via selected bot management providers like **Akamai, Cloudflare, and F5**). [Complete this form](https://forms.cloud.microsoft/r/feSSnFeQMq "https://forms.cloud.microsoft/r/fessnfeqmq") to express interest in Microsoft platform registration.
Browser automation tool works across agent types - prompt, copilot harness or hosted agents. Learn more [here](https://devblogs.microsoft.com/foundry/?p=3334&preview=true).

## Computer Use: Explore full power of CUA models with this tool

When the automation scenarios need both desktop and browser automation then developers can lean on to **Computer Use Tool in Foundry Agent Service**. Happy to announce that [Computer use tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/computer-use?pivots=python) is generally available with OpenAI’s computer use supported models where customers bring their own harness and target application and utilize the specific actions to complete computer use related tasks.
[![ignite26 foundry computer use image](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-computer-use.gif)](https://devblogs.microsoft.com/foundry/wp-content/uploads/sites/89/2026/11/ignite26-foundry-computer-use.gif)
In addition, developers will have astreamlined setup experience to attach the Windows 365 for Agents Model Context Protocol (MCP) to theiragents to execute computer-use tasks on governed Cloud PCs. [Complete this form](https://forms.cloud.microsoft/r/VysZSGExLX) if you’re interested in participating in the limited preview.

## Get started: build a shared troubleshooting toolbox

Create a versioned analysis skill, combine it with public documentation and Web Search, and expose the set through one MCP endpoint.
Use a model deployment that supports the Shell tool. The sample mounts the skill in a managed Shell container for the prompt agent and also exposes it to compatible MCP Skills clients.

### 1. Create the skill and toolbox

```
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import (
    MCPToolboxTool,
    ShellToolboxTool,
    SkillInlineContent,
    SkillReferenceParam,
    ToolboxShellContainerAutoEnvironment,
    ToolboxSkillReference,
    ToolSearchToolboxTool,
    WebSearchToolboxTool,
)
from azure.identity import DefaultAzureCredential

endpoint = "https://<account>.services.ai.azure.com/api/projects/<project>"

with (
    AIProjectClient(
        endpoint=endpoint, credential=DefaultAzureCredential(), allow_preview=True,
    ) as project,
):
    skill = project.beta.skills.create(
        name="ops-analysis",
        inline_content=SkillInlineContent(
            description="Investigate an operational issue and recommend next steps.",
            instructions="""# Ops analysis
- Gather metrics, incident details, and deployment history when available.
- Compare equivalent time windows and show the calculations.
- Separate observed facts, hypotheses, and missing evidence.
- Use public documentation to support troubleshooting recommendations.
- Cite the source of each factual claim.
- If operational data is unavailable, ask for it. Do not invent it.
- Recommend a next action; do not change a service without explicit approval.
""",
        ),
    )
    version = project.toolboxes.create_version(
        name="ops-analysis-starter",
        description="Public troubleshooting references and shared ops guidance.",
        tools=[
            MCPToolboxTool(
                server_label="mslearn",
                server_url="https://learn.microsoft.com/api/mcp",
                require_approval="never",
            ),
            WebSearchToolboxTool(name="public_web"),
            ShellToolboxTool(
                name="ops-analysis-shell",
                environment=ToolboxShellContainerAutoEnvironment(
                    skills=[
                        SkillReferenceParam(
                            skill_id=skill.skill_id, version=skill.version
                        )
                    ],
                ),
            ),
            ToolSearchToolboxTool(),
        ],
        skills=[ToolboxSkillReference(name=skill.name, version=skill.version)],
    )
    print(f"Skill version: {skill.version}")
    print(f"Toolbox version: {version.version}")
    print(
        f"{endpoint}/toolboxes/{version.name}"
        f"/versions/{version.version}/mcp?api-version=v1"
    )
```

### 2. Use the toolbox in a prompt agent

Set the project endpoint, your model deployment name, and the toolbox endpoint printed in step 1.

```
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import MCPTool, PromptAgentDefinition
from azure.identity import DefaultAzureCredential

endpoint = "https://<account>.services.ai.azure.com/api/projects/<project>"
model_deployment = "<model-deployment-name>"
toolbox_endpoint = "<version-specific MCP endpoint printed above>"

with (
    AIProjectClient(
        endpoint=endpoint, credential=DefaultAzureCredential(), allow_preview=True,
    ) as project,
):
    agent = project.agents.create_version(
        agent_name="ops-troubleshooter",
        definition=PromptAgentDefinition(
            model=model_deployment,
            instructions=(
                "Use the toolbox's Shell tool to read and follow the ops-analysis skill. "
                "Use the toolbox's search tools for documentation. "
                "Cite sources; ask for missing data."
            ),
            tools=[
                MCPTool(
                    server_label="ops_toolbox",
                    server_url=toolbox_endpoint,
                    require_approval="never",
                )
            ],
        ),
    )
    with project.get_openai_client(agent_name=agent.name) as openai:
        response = openai.responses.create(
            input=(
                "Use the ops-analysis skill to find Microsoft Learn guidance for high latency "
                "in Azure App Service. Summarize three checks and cite sources."
            )
        )
        if response.status != "completed":
            raise RuntimeError(response.model_dump_json())
        print(response.output_text)
```

## Start with one workflow. Reuse what works.

Start with the [Toolbox quickstart](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-toolbox-agent) to connect your first agent. Choose a scenario where your team keeps repeating the same integrations or instructions, then point the next agent at the same default endpoint. Use monitor dashboard to see what gets used and where calls fail, and pin versions where you need a controlled rollout.
