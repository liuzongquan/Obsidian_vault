---
title: "AI Agents: Meet the Azure Cosmos DB vNext Emulator"
source: "Microsoft for Developers"
category: "技术工程"
score: 73
published: "2026-10-15T21:38:16+08:00"
link: "https://devblogs.microsoft.com/cosmosdb/ai-agents-meet-the-azure-cosmos-db-vnext-emulator"
tags: ["Cosmos DB", "vNext Emulator", "AI Agent"]
---

# AI Agents: Meet the Azure Cosmos DB vNext Emulator

微软称Azure Cosmos DB vNext Emulator因适配AI编码agent工作流而使用量显著上升。

[阅读原文](https://devblogs.microsoft.com/cosmosdb/ai-agents-meet-the-azure-cosmos-db-vnext-emulator)

## 内容

Over a typical 2 day window, we record 10 times as many emulator sessions lasting more than 30 minutes for [vNext](https://learn.microsoft.com/azure/cosmos-db/emulator-linux) as for the legacy emulator. Our bet is that agentic development is helping drive the difference!

The appeal is straightforward: coding agents need a database they can run anywhere. They also need a database they can start, seed, test against and debug as they work. Our vNext emulator fits that workflow naturally.

[![An AI coding agent and a containerised Cosmos DB vNext Emulator exchanging application requests and test feedback inside a disposable workspace.](https://devblogs.microsoft.com/cosmosdb/wp-content/uploads/sites/52/2026/10/hero.svg)](https://devblogs.microsoft.com/cosmosdb/wp-content/uploads/sites/52/2026/10/hero.svg)

## 

## A different kind of developer

With the vNext emulator, we're building for a broader idea of the developer: a person at a keyboard, a coding agent, or the two working together. The original priorities of portability, lighter infrastructure and faster startup give us a strong foundation. Today, agentic workflows are explicitly part of how we think about the emulator's evolution.

A coding agent doesn't just need to write an SDK call. It needs to create the database, load test data, run the application, inspect what happened and repeat. Ideally, it can do that inside a workspace that disappears when the task ends.

[Copilot's hosted coding agent](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment) defaults to ephemeral Ubuntu; [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments) creates isolated workspaces. Local tools such as [Codex CLI](https://github.com/openai/codex), [Claude Code](https://code.claude.com/docs/en/sandbox-environments) and [OpenClaw](https://docs.openclaw.ai/gateway/sandboxing) offer different execution and isolation options. Docker access isn't universal, but portable local infrastructure fits many of these workflows.

## 

## Why "vNext" if it is already GA?

**GA describes release status. vNext distinguishes two different emulator architectures.**

The legacy emulator uses the Azure Cosmos DB service codebase and remains valuable for high-fidelity compatibility testing, particularly on Windows. Older Linux containers exist too, with [platform limitations](https://learn.microsoft.com/azure/cosmos-db/emulator). Neither emulator reproduces every cloud-service capability.

The vNext emulator takes a lighter, portable approach to emulating common workflows on Azure Cosmos DB. Its Linux container supports [Windows, macOS and Linux hosts on x64 and ARM64](https://devblogs.microsoft.com/cosmosdb/announcing-general-availability-of-the-azure-cosmos-db-vnext-emulator/), with [faster startup among its design goals](https://devblogs.microsoft.com/cosmosdb/introducing-the-new-linux-based-azure-cosmos-db-emulator-preview/). For short-lived jobs, startup and resource overhead are part of the developer experience, not background details.

Our longer-term direction is for vNext to replace our legacy emulator as its coverage matures. GA doesn't mean that transition is complete. `vnext-latest` identifies the vNext image stream; pin a tested release or digest in CI.

## 

## Enhancements for coding agents

Recent vNext releases give agents more ways to act on a database, not just generate code for one.

**Prepare fixtures without a seeding application.** The [bundled shell and startup scripts](https://github.com/Azure/azure-cosmos-db-emulator-docker/releases/tag/EN20260430) let an agent create test data, then inspect it non-interactively with `cosmoshell.sh -c`. Mount `.csh` scripts at `/init` and set `ENABLE_INIT_DATA=true`; initialization runs on first startup, not before every test.

**Diagnose before rewriting code.** With [OTLP export and a collector](https://github.com/Azure/azure-cosmos-db-emulator-docker/blob/master/docs/opentelemetry.md), shell [`--otel`](https://github.com/Azure/azure-cosmos-db-emulator-docker/releases/tag/EN20260706) correlates client and gateway spans. An agent can inspect the failing operation alongside test assertions instead of guessing from an exception. Logs and traces feed **Debug / Diagnose** separately from test results.

**Exercise the SDK's negotiated protocol.** [October's CosmosBinary support](https://github.com/Azure/azure-cosmos-db-emulator-docker/releases/tag/EN20261008) lets agents test binary request/response paths locally; JSON remains supported. The existing HTTP/2 thin-client gateway (GW 2.0) is separate from Nacelle's HTTP/1.1 main gateway.

**Check generated container definitions.** October's stricter indexing-metadata validation helps catch configuration mistakes before deployment. It is groundwork for indexing, not full index execution or performance parity.

**Explore parallel test workloads.** October's experimental [Nacelle](https://github.com/microsoft/nacelle) gateway addresses some concurrency issues. Try `--gateway-engine nacelle` when test workers share an emulator; further improvements are planned, not measured gains promised here.

**Test retrieval code locally.** [June added vector search](https://github.com/Azure/azure-cosmos-db-emulator-docker/releases/tag/EN20260602). An agent can use synthetic embeddings and expected result IDs to test retrieval logic, not merely produce a plausible query.

[![An isolated Linux environment containing the loop: AI Coding Agent, Application Code, Cosmos DB SDK, vNext Emulator, Test Results, Debug / Diagnose, and back to the agent. A separate path supplies emulator logs and correlated shell/gateway traces to diagnosis.](https://devblogs.microsoft.com/cosmosdb/wp-content/uploads/sites/52/2026/10/development-loop.svg)](https://devblogs.microsoft.com/cosmosdb/wp-content/uploads/sites/52/2026/10/development-loop.svg)

## 

## Try it in your agent's workflow

On a Linux host with Docker access, start a headless instance:

```
docker run --detach --rm --name cosmos-agent \
  --publish 127.0.0.1:8081:8081 \
  --publish 127.0.0.1:8080:8080 \
  --env ENABLE_CONSOLE_EXPORTER=true \
  mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-EN20261008 \
  --enable-explorer false
```

Use gateway mode and a bounded wait on `http://localhost:8080/ready`. HTTP is the default; .NET and Java need the documented [HTTPS/certificate setup](https://learn.microsoft.com/azure/cosmos-db/emulator-linux). Stop and remove the instance with `docker stop cosmos-agent`.

Run your existing integration suite first. Then evaluate Nacelle separately by appending `--gateway-engine nacelle` and comparing the same workload. Keep fixtures and configuration fixed.

Review the release's compatibility warning before upgrading. Keep the emulator isolated: authentication isn't enforced, and local tests don't replace Azure validation.

Choose one approach for your next project:

* **Guide your coding agent as you iterate:** [Azure Cosmos DB Agent Kit](https://github.com/AzureCosmosDB/cosmosdb-agent-kit) supplies Cosmos DB best-practice skills within your existing development workflow.
* **Guide your coding agent with a specification:** [GitHub Spec Kit](https://github.com/github/spec-kit) structures the work around a specification, plan and implementation tasks. The [Cosmos DB extension](https://github.com/AzureCosmosDB/spec-kit-cosmosdb) (preview) adds database-specific commands and reviews. Read more about [specification-driven development (SDD) for Cosmos DB](https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/).

Either way, try vNext as your local test database and [share feedback](https://github.com/Azure/azure-cosmos-db-emulator-docker).

## 

## About Azure Cosmos DB

Azure Cosmos DB is a fully managed NoSQL and vector database for modern applications, including AI. Ready to move beyond local testing? [Try Azure Cosmos DB for free](https://cosmos.azure.com/try/).

Follow us on [X](https://twitter.com/AzureCosmosDB), [YouTube](https://aka.ms/AzureCosmosDBYouTube) and [LinkedIn](https://www.linkedin.com/company/azure-cosmos-db/) for product updates and developer walkthroughs.
