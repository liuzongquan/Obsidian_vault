---
title: "Security Review now supports Deep Scans"
source: "Vercel News"
category: "行业资讯"
score: 70
published: "2026-12-01T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-security-deep-scans"
tags: ["Vercel", "Deep Scans", "代码安全扫描"]
---

# Security Review now supports Deep Scans

Vercel Security Review 新增 Deep Scans，用并行安全智能体扫描全代码库漏洞。

[阅读原文](https://vercel.com/changelog/vercel-security-deep-scans)

## 内容

Vercel Security Review can now run Deep Scans, which review your entire codebase for vulnerabilities. Scans can be run on a repository or project.

* For projects, a Deep Scan reviews the root directory and the local packages it depends on in the same repository.
* For repositories, a Deep Scan reviews all of the code in a repository, including code not deployed by projects.

## How Deep Scans work

A Deep Scan snapshots your default branch, splits the code that can run into partitions, and reviews each partition with its own Security Review agent. Agents run in parallel and read each file’s commit history, so they can catch changes like a removed authorization check. They analyze source only and never run your code.

Preparing a scan plans the partitions and estimates the cost. Nothing is billed until you start it. Vulnerabilities appear as reviews finish, and later scans skip partitions that haven’t changed.

A Deep Scan doesn’t review other branches or later commits. Diff Scans cover those.

## Get started

Deep Scans can be run by team Owners or Members with Security Review enabled.

To start a deep scan in the dashboard:

1. Select **Scans** in your sidebar, then click **New Deep Scan**.
2. Select the project or repository to scan and a model.
3. (Optional) Select **Skip Cache** to scan all code, including code earlier scans already covered.
4. Click **Prepare Scan**.

To start a deep scan via the CLI:

1. Update to the latest version of Vercel CLI.
2. From a directory linked to your project, prepare the scan: `vercel security scan`
3. To specify a project or repository, add `--project <name>` or `--repository <owner>/<repo>`.
4. After your scan is prepared, you can check the number of reviews and the estimated cost in the output, then start the scan with: `vercel security scan start`

## Pricing

Cost scales with the length of your commit history and the amount of code those commits touch. Each scan shows an estimate before you start it.

Read the [Deep Scans documentation](https://vercel.com/docs/agent/security-review/deep-scans) and the [Security Review announcement](https://vercel.com/blog/vercel-security-review) to learn more. To run full-repository scans on your own infrastructure with your own model keys, run [deepsec](https://vercel.com/oss/deepsec).

[Read more](https://vercel.com/changelog/vercel-security-deep-scans)
