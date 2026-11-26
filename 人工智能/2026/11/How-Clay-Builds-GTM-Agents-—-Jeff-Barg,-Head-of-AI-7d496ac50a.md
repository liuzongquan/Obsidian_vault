---
title: "How Clay Builds GTM Agents — Jeff Barg, Head of AI"
source: "Latent Space"
category: "人工智能"
score: 84
published: "2026-11-27T06:44:44+08:00"
link: "https://latent.space/p/how_clay_builds_gtm_agents_jeff_barg_head_of_ai/"
tags: ["Clay", "GTM Agents", "Claude Code"]
---

# How Clay Builds GTM Agents — Jeff Barg, Head of AI

Clay AI负责人Jeff Barg谈构建GTM Agent：用户使用自有Agent与Claude Code各约五成，并复盘OpenAI临时取消ChatGPT应用发布。

[阅读原文](https://latent.space/p/how_clay_builds_gtm_agents_jeff_barg_head_of_ai/)

## 内容

[Clay](https://www.clay.com/) wants you to get about the same results whether you use its own agent or point Claude Code at Clay. Usage is already split close to 50/50 between Clay’s agent and outside harnesses. In this episode, we chat with Jeff Barg, Head of AI at Clay, about what it takes to build go-to-market infrastructure that any agent can use.

Jeff joined Clay when it [acquired Avenue](https://clay.com/blog/avenue), the ops alerting startup he cofounded. At the time, Clay had about 50 people, and Avenue had five. AI was already a big part of how Clay thought about its product, but nobody there worked on AI. Since then, the business has grown roughly 10x, and the team is up to around 600 people. In September, Clay [raised $115 million at a $7.1 billion valuation](https://www.clay.com/blog/series-d).

By Jeff’s napkin math, it would cost about $1,500 to check all 40 million companies in Clay’s database against your ideal customer profile with a classifier like TypeSafe’s Jev. Models have been acing Clay’s lead-qualification evals for about a year now. Jeff sees more value in using frontier models for orchestration and deep research. We also talk about why customers hate picking a model, how Clay plans to pick one for them, and why the team still runs its agents on a system it built with BullMQ, without Temporal or LangGraph.

Jeff tells us what happened when OpenAI called off Clay’s ChatGPT apps launch with two days to go. We get into why customers hated Workflows at first, how agents came to build most workflows, and when post-training pays off. We also talk about why agents still can’t debug other agents, even as Clay’s agent can count its YC customers in about a minute.

**Sculptor started as a tool loop. Now it's a coding agent.**

When Jeff took over as Head of AI, one engineer was doing all of Clay’s agent work. He soon left to start his own company. Claude Code changed what Jeff wanted to build. His first launch was Sculptor, which shipped in September 2025 on models from the Sonnet 3.5 era. It ran a set of tools in a loop with a system prompt the team had spent a lot of time tuning. It was great at adding columns but terrible at booking ten qualified meetings.

The evals didn’t catch much. Clay used an LLM to judge which tools Sculptor called. That missed things people actually did with it, like asking it to analyze a table or giving it an enterprise table with millions of rows.

Jeff took away three lessons. Coding agents are really good at Bash and Python. Sculptor’s tools were too limited to do much by stringing them together. And the agent couldn’t see CRM data or campaign results. So Clay rebuilt Sculptor as a coding agent on the Pi harness. It runs the Clay CLI in a cloud sandbox. A new data layer called Audiences matches records across the CRM and Gong so the agent can see them together.

[Jump to the Sculptor discussion →](https://youtu.be/qjPcaZf_plo?t=1125)

**Most companies post-train too early**

For Jeff’s first eighteen months at Clay, the team talked about training its own models. It only started to look viable in the past couple of months. Jeff sees two ways to bring costs down. First, swap in an off-the-shelf open-weight model, which is already much cheaper than Opus. Then you can post-train a smaller model on your own tools and queries until it does as well as Opus on your tasks.

Jeff sees companies make two mistakes here. One is trying to beat the frontier models, which is still really hard even in a single domain. The other is starting before you spend enough on inference for the savings to matter. Jeff puts that threshold somewhere between $10 million and $100 million.

[Jump to the post-training discussion →](https://youtu.be/qjPcaZf_plo?t=1668)

**$1,500 to score every company in the world**

Clay hasn’t put TypeSafe’s Jev into production yet, but Jeff has run the numbers. Clay’s database has about 40 million companies. A LinkedIn page is roughly a thousand tokens, and an ideal customer profile adds about 500 more. Ask a classifier whether each company is a good fit, and the bill for all 40 million comes to around $1,500. Today, most customers qualify a list of maybe 10,000 companies. At these prices, you can start with the entire market.

Jeff puts a good enrichment budget at $1 to $10 per qualified lead and $10 to $100 per booked call. He thinks qualification itself is close to solved. Models have been scoring about as high as they can on Clay’s evals for roughly a year. Just about any model from the past year can pull a company’s latest funding round. Frontier models still matter for deep prospecting research and for orchestration, where Jeff says the best plays can be ten to a hundred times as effective as an average one.

[Jump to the Jev discussion →](https://youtu.be/qjPcaZf_plo?t=1835)

**Customers hate the model selector**

Customers complain when they see Clay’s model selector. They can’t check the evals for their use case every time a new model ships, and they shouldn’t have to. Clay is about to launch an automatic router that picks a model for each task. There’s no fancy branding. Finding Apple’s CEO is a very different job from finding the CEO of an obscure local company.

The selector isn’t going away. Agency owners and power users still want control. Everyone else just wants to get on with their work. Clay has to earn their trust before they’ll leave it on auto.

[Jump to the model routing discussion →](https://youtu.be/qjPcaZf_plo?t=2056)

**No Temporal, no LangGraph**

Clay built most of its agent stack itself. It uses BullMQ to keep agent jobs running, Postgres and ClickHouse for product data, and Snowflake for analytics. Jeff isn’t sure how BullMQ will hold up if usage grows another tenfold, but it’s held up so far. Clay recently shipped 25 to 30 new integrations. Contracts and testing took longer than the engineering work.

Where Clay did run into trouble was scale. People run an agent per row, so if someone starts a run on a table of 50,000 companies, inference demand spikes all at once. Clay brought in LangSmith to see what was happening. The team also built a way to throttle requests and to pause and resume work when a provider goes down or starts rate-limiting. The harder part is keeping things fair. Someone running a workflow for ten people still needs it to run when an enterprise customer is enriching a million rows.

[Jump to the infrastructure discussion →](https://youtu.be/qjPcaZf_plo?t=2535)

**Built for every agent, not just Clay's**

Clay plans to ship a sandboxed agent that’s free to use any of Clay’s tools and building blocks. Jeff wants someone using Clay from Claude Code to get about the same results. People should be able to use Clay wherever they already work. Usage is already much closer to a 50/50 split between Clay’s agent and outside harnesses than Jeff expected.

The push came from inside Clay. Its own go-to-market team lived in Cursor and wouldn’t leave it, so they asked for a CLI. The MCP team switched over to build it, and Clay’s sales team now does deal prep in Codex. So why build a first-party agent at all? Plenty of customers live in the Clay UI and want an agent right there.

[Jump to the agent platform discussion →](https://youtu.be/qjPcaZf_plo?t=2906)

**Keep building when the plan blows up**

Jeff thinks it takes more courage to change plans at 600 people than it did at 50. Clay was a launch partner for ChatGPT apps. In the middle of the quarter, Clay put about a quarter of its engineers on the integration for a month. Two days before launch, OpenAI postponed it indefinitely. Clay kept building on the assumption that OpenAI would change its mind. Three or four days later, it did.

When Clay first showed customers Workflows, they were confused. Some were upset. They wanted their spreadsheet. Now agency owners like it, and a growing share of the work that used to run in tables runs in Workflows. Most workflows are built with the CLI or the agent. CEO Kareem Amin spent five years building Clay when almost nothing was working. Jeff still sees that persistence in the company today.

[Jump to the ChatGPT apps discussion →](https://youtu.be/qjPcaZf_plo?t=3266)

**Agents still can't debug agents**

What Jeff wants most is a model that can read a long agent trace and tell him where the run went wrong. Today’s models tend to flag whichever step took a long time, even when the mistake was somewhere else. Clay would like to pull traces from bad runs, have an agent review them and use what it finds to improve the agent automatically. That still doesn’t work, and Clay writes a lot of its skills by hand.

Models still make basic mistakes, like retrying the same CLI command with the same inputs over and over. But when Jeff wanted to know how many YC companies use Clay, he asked the agent and had the answer in about a minute. A year ago, he would’ve had to scrape the batch, get access to Snowflake and cross-reference the two by hand.

[Jump to the agent debugging discussion →](https://youtu.be/qjPcaZf_plo?t=4199)

**Show notes**

* [Clay](https://www.clay.com/) — the go-to-market platform where Jeff is Head of AI.
* [Clay raises $115M to be the AI growth engine for every company](https://www.clay.com/blog/series-d) — the September Series D at a $7.1 billion valuation, led by Wellington.
* [Clay acquires Avenue to help growth teams act on intent signals](https://clay.com/blog/avenue) — the January 2025 deal that brought Jeff's team to Clay.
* [How Clay Scales GTM Agents](https://www.youtube.com/watch?v=LmQtSORYPfw) — Jeff's LangChain Interrupt talk on running Clay's agents in production.
* [Clay Agent Plugin (CLI & API)](https://clay.com/changelog/clay-agent-plugin-cli-api) — the CLI and API that let Claude Code and Codex work directly with Clay.
* [Inside Clay Workflows](https://www.clay.com/blog/the-story-of-clay-workflows) — how Workflows was built, including the table view customers asked to get back.
* [Sellers have a new AI edge: Clay in ChatGPT](https://www.clay.com/blog/clay-in-chatgpt) — the ChatGPT app launch from Jeff's story.
* [Sculpt recap: Building the self-learning revenue engine](https://www.clay.com/blog/sculpt-2026-recap) — Clay's October launches, including its new agent and Workflows.
* [TypeSafe launched Jev because sequential LLMs are "totally useless for computers"](https://thenewstack.io/typesafe-jev-system-one/) — The New Stack on the classifier model behind Jeff's $1,500 math.

**Timestamps**

* [0:00](https://youtu.be/qjPcaZf_plo?t=0) Intro
* [0:55](https://youtu.be/qjPcaZf_plo?t=55) Meet Jeff Barg, Head of AI at Clay
* [3:27](https://youtu.be/qjPcaZf_plo?t=207) What a GTM engineer actually is
* [8:21](https://youtu.be/qjPcaZf_plo?t=501) Selling Avenue to Clay at 5 people
* [16:10](https://youtu.be/qjPcaZf_plo?t=970) An AI-forward company with zero people on AI
* [18:45](https://youtu.be/qjPcaZf_plo?t=1125) Claygents vs. Sculptor
* [24:49](https://youtu.be/qjPcaZf_plo?t=1489) Why Clay rebuilt its agent around a coding agent
* [27:48](https://youtu.be/qjPcaZf_plo?t=1668) When post-training and open-weight models pay off
* [30:35](https://youtu.be/qjPcaZf_plo?t=1835) Qualifying every company in the world for $1,500
* [32:40](https://youtu.be/qjPcaZf_plo?t=1960) Where you still need frontier intelligence
* [34:16](https://youtu.be/qjPcaZf_plo?t=2056) Why users hate the model selector
* [37:09](https://youtu.be/qjPcaZf_plo?t=2229) How Clay evals its agent
* [42:15](https://youtu.be/qjPcaZf_plo?t=2535) No Temporal, no LangGraph: Clay's hand-rolled stack
* [45:44](https://youtu.be/qjPcaZf_plo?t=2744) What broke when agents scaled
* [48:26](https://youtu.be/qjPcaZf_plo?t=2906) Why Clay's agent shouldn't beat Clay + Claude Code
* [54:26](https://youtu.be/qjPcaZf_plo?t=3266) OpenAI cancelled Clay's launch two days out
* [1:00:11](https://youtu.be/qjPcaZf_plo?t=3611) Workflows: from user backlash to agent-built
* [1:09:59](https://youtu.be/qjPcaZf_plo?t=4199) Why agents still can't debug their own traces
