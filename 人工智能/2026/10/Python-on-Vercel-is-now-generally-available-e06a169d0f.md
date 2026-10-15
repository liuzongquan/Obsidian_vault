---
title: "Python on Vercel is now generally available"
source: "Vercel News"
category: "人工智能"
score: 63
published: "2026-10-15T08:00:00+08:00"
link: "https://vercel.com/changelog/python-on-vercel-is-now-generally-available"
tags: ["Python SDK", "AI SDK", "Vercel 运行时"]
---

# Python on Vercel is now generally available

Vercel 将 Python 列为一等语言，提供 Sandbox、AI SDK、Queues、Workflow 等原生 Python SDK。

[阅读原文](https://vercel.com/changelog/python-on-vercel-is-now-generally-available)

## 内容

[Python](https://vercel.com/docs/functions/runtimes/python) is now a first-class language and runtime on Vercel. Build APIs, full-stack applications, and AI agents with native Python SDKs and a shared development and deployment workflow for your Python backend and JavaScript frontend.

## Python framework and runtime support

Vercel handles the infrastructure so you can focus on your application:

* **Automatic framework support:** FastAPI, Flask, and Django applications are automatically recognized and configured, with framework-specific support for serving static assets through the Vercel CDN.
* **Native Python runtime and tooling:** Vercel runs CPython on Linux and supports `uv` and `pyproject.toml` for dependency management.
* **Compute for APIs and workers:** Scale request-driven applications with Fluid compute and run long-running pull-based workloads with Vercel Daemons.

## Native Python SDKs

Within your application, Python SDKs let you build agents, run untrusted code, and orchestrate durable workflows.

* [Sandbox](https://vercel.com/docs/sandbox/python-sdk-reference): Give your application or agent an isolated Linux VM on demand.
* [AI SDK for Python](https://ai-python.dev/) (Beta): Generate or stream model responses and call tools. Get started with `uv add ai`.
* [Workflow SDK for Python](https://workflow-sdk.dev/docs/getting-started/python) (Beta): Persist execution state and retry failed workflow steps.
* [Queues](https://vercel.com/docs/queues/python-sdk) (Beta): Send and receive messages for background work.
* [Connect](https://vercel.com/docs/connect/python-sdk-reference): Obtain credentials for calling external APIs.
* [Blob](https://vercel.com/docs/vercel-blob/python-sdk-reference): Upload and retrieve files in object storage.

Use the SDKs individually or combine them in the same Python application.

## Your frontend and backend, together

For full-stack applications, [Vercel Services](https://vercel.com/docs/services) allows you to deploy your frontend and backends together in one project, with shared previews and atomic deployments and rollbacks. Within that project, you can view logs by service and connect backends privately through service bindings.

For a frontend in `frontend/` and a FastAPI `app` defined in `backend/main.py`, add this `vercel.toml` at the repository root.

Requests under `/api/` reach matching FastAPI routes with the path unchanged, while other requests reach the frontend. Run both services locally with `vercel dev`, then deploy them together from the same repository.

Read the [Python documentation](https://vercel.com/docs/functions/runtimes/python) to get started.

[Read more](https://vercel.com/changelog/python-on-vercel-is-now-generally-available)
