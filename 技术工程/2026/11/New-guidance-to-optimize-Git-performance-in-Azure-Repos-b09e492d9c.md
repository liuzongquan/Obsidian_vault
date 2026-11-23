---
title: "New guidance to optimize Git performance in Azure Repos"
source: "Microsoft for Developers"
category: "技术工程"
score: 64
published: "2026-11-24T02:00:44+08:00"
link: "https://devblogs.microsoft.com/devops/new-guidance-to-optimize-git-performance-in-azure-repos"
tags: ["Git性能", "Azure Repos"]
---

# New guidance to optimize Git performance in Azure Repos

微软发布Azure Repos中Git性能优化指南，指出二进制提交、生成文件重排等问题。

[阅读原文](https://devblogs.microsoft.com/devops/new-guidance-to-optimize-git-performance-in-azure-repos)

## 内容

Git works well for most development workflows. But a change that seems harmless can make a repository harder to work with. Here are a few examples of how that can happen.

## Committing binaries directly to your repository

Binaries are more likely than source code files to differ a lot between versions, so delta compression is less effective. This makes the repository grow faster.

[![Diagram showing a one-line source edit adding a 20 MB binary delta and growing a Git repository from 100 MB to 120 MB.](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-binary-growth-1024x384.webp)](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-binary-growth.webp)

## Reordering generated content

If you use generated text that adds or removes a small amount of data with each change, but the data isn't ordered consistently, Git then ends up storing extra data for what would otherwise be a small update.

[![Git diff comparison: stable ordering shows one removed and one added line; reordered keys show five removed and five added lines.](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-generated-file-ordering-1024x384.webp)](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-generated-file-ordering.webp)

## Downloading more data than you need

By default, `git clone <repo-url>` downloads data for all branches on the remote. A large file pushed to one developer's branch can therefore slow down cloning for others, even if that branch is never merged into `main`.

[![Diagram comparing a 104 MB standard Git clone with a 1 MB single-branch clone of main when another branch contains a large file.](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-clone-branch-comparison-1024x384.webp)](https://devblogs.microsoft.com/devops/wp-content/uploads/sites/6/2026/09/repo-optimization-clone-branch-comparison.webp)

To help you understand and address issues like these, we've published new guidance for Azure Repos: [Optimize repository performance](https://learn.microsoft.com/en-us/azure/devops/repos/git/optimize-repository-performance?view=azure-devops).

The guide walks you through checking repository health, finding what's contributing to growth, and reducing the data transferred during clones and fetches.

Let us know in the comments what repository performance challenges you've run into and how you solved them.
