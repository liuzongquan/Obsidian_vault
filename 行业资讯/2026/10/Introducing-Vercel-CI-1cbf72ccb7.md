---
title: "Introducing Vercel CI"
source: "Vercel News"
category: "行业资讯"
score: 71
published: "2026-10-28T15:00:00+08:00"
link: "https://vercel.com/blog/introducing-vercel-ci"
tags: ["Vercel CI", "增量构建", "Hive"]
---

# Introducing Vercel CI

Vercel 官方博客详解 Vercel CI：读取 turbo.json 按变更跑任务、默认开启远程缓存，构建跑在 Hive 计算层。

[阅读原文](https://vercel.com/blog/introducing-vercel-ci)

## 内容

Coding agents are opening more pull requests than ever, and each one waits on CI before anyone can review or merge it. Most CI systems run the entire workflow on every push, even a one-line change. The more your agents push, the more time you spend waiting on CI.

Today, we're announcing Vercel CI in Beta. It runs only the tasks affected by your code change, and spins up only the compute those checks need, the same way [Fluid compute](https://vercel.com/blog/fluid-compute-takes-any-shape) scales with your traffic.

At Vercel, our CI now keeps up with our coding agents. Time from `git push` to "CI passed" is **2-6x faster** than it was before.

## How it works

Vercel CI uses Turborepo to understand your tasks and which ones depend on each other. It reads `turbo.json`, so if you're already using Turborepo, there's no separate CI config to write.

If you're not on Turborepo yet, add `turbo.json` and the `turbo` package. It works in single-package repos too.

Then tag the tasks you want Vercel CI to run.

`"tags": ["ci"]` is all you need to get started. No workflow YAML to maintain, no drift between your CI config and `turbo.json`, and Remote Cache is on by default.

When you or your agent push code, Vercel CI determines which tasks need to run based on the change. Tasks whose inputs haven't changed come from cache. The remaining tasks each run on their own machine, powered by [Hive](https://vercel.com/blog/a-deep-dive-into-hive-vercels-builds-infrastructure), Vercel's compute layer, and start as soon as their dependencies finish.

Vercel CI gives each task the compute it needs and nothing more.

## Running your CI on Vercel

To get started, follow the [documentation](https://vercel.com/docs/ci) or prompt your agent from your repo:

Once set up, you or your agent can watch and inspect CI through the [Vercel dashboard](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fci&title=CI), [Vercel CLI](https://vercel.com/docs/cli/ci), or [Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp). When something fails, go straight to the failing task, see what's blocked behind it, and open its logs, or search across recent runs to see whether a test has been flaky all week.

Vercel CI posts a check to your pull request on GitHub, so your existing branch protection rules can block merges on failure, the same way they do today.

## Closing the loop

Vercel CI has already completed nearly 8 million tasks across our own repositories and the private beta, and we're just getting started. We're working to keep shrinking the time between writing code and running it in production.

As we work toward general availability, we plan to add:

* Advanced observability
* A `vc ci` CLI command for distributed execution before pushing code
* More granular test selection

[Vercel CI is available in Beta today](https://vercel.com/changelog/vercel-ci-is-now-in-beta) on all plans. [Read the docs](https://vercel.com/docs/ci) and try it on your repository.

[Read more](https://vercel.com/blog/introducing-vercel-ci)
