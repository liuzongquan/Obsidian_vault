---
title: "Vercel CI is now in beta"
source: "Vercel News"
category: "行业资讯"
score: 70
published: "2026-10-29T03:00:00+08:00"
link: "https://vercel.com/changelog/vercel-ci-is-now-in-beta"
tags: ["Vercel CI", "Turborepo", "Beta"]
---

# Vercel CI is now in beta

Vercel 推出 Vercel CI 测试版，基于 Turborepo 只运行受影响任务，内部 push 到 CI 通过提速 2-6 倍。

[阅读原文](https://vercel.com/changelog/vercel-ci-is-now-in-beta)

## 内容

You can now run CI for your Turborepo with one line of configuration.

In Vercel's internal repositories, our wait time from `git push` to "CI passed" is 2-6x shorter, dramatically improving our CI's ability to keep up with our coding agents.

To get started, prompt your agent in your repo:

Each task marked with a `ci` tag runs on every push. Vercel CI automatically takes care of:

* Only running CI that is affected by your code changes
* Task caching with [Vercel Remote Cache](https://vercel.com/docs/monorepos/remote-caching#vercel-remote-cache)
* Installing dependencies once per run
* Caching dependencies across code updates

To learn more:

* [Check out our blog post](https://vercel.com/blog/introducing-vercel-ci)
* [Visit the documentation](https://vercel.com/docs/ci)
* [Discuss Vercel CI on the Community announcement](https://community.vercel.com/t/introducing-vercel-ci/51548)

[Read more](https://vercel.com/changelog/vercel-ci-is-now-in-beta)
