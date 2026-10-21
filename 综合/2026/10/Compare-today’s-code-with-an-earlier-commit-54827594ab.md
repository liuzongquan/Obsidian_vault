---
title: "Compare today’s code with an earlier commit"
source: "Visual Studio Blog"
category: "综合"
score: 60
published: "2026-10-21T22:00:30+08:00"
link: "https://devblogs.microsoft.com/visualstudio/compare-todays-code-with-an-earlier-commit/"
tags: ["Visual Studio", "Git对比", "工作树"]
---

# Compare today’s code with an earlier commit

Visual Studio 2026 18.11 新增 Compare with Working Tree，可直接将历史提交与当前未提交代码对比。

[阅读原文](https://devblogs.microsoft.com/visualstudio/compare-todays-code-with-an-earlier-commit/)

## 内容

You know a change was present in an earlier commit, and you want to see how the code in front of you differs now. Comparing two commits answers part of that question, but it leaves out work you haven’t committed yet.

Visual Studio 2026 version 18.11 adds **Compare with Working Tree** to the repository-level commit workflow. You can compare a historical commit with your current code without checking out that commit or leaving your current branch.

1. Open commit history or use the branch list to reach the commit you want to inspect.
2. Right-click the commit and select **Compare with Working Tree**.
3. In the compare view, select changed files to inspect their diffs.

![Commit context menu in Git Repository with Compare with Working Tree selected](https://devblogs.microsoft.com/visualstudio/wp-content/uploads/sites/4/2026/10/compare-working-tree-command.webp)

The selected commit is the baseline which gets compared with your working tree. Visual Studio will list every file that differs, not just the ones changed in that commit.

![Side-by-side comparison of Calculator.cs at a historical commit and in the working tree, with changed files listed on the right](https://devblogs.microsoft.com/visualstudio/wp-content/uploads/sites/4/2026/10/commit-working-tree-diff.webp)

See [Browse your repository history in Visual Studio](https://learn.microsoft.com/visualstudio/version-control/git-browse-repository?view=visualstudio) to trace when a problem was introduced or to check out a commit and run older code.

Thanks for the [community request](https://developercommunity.visualstudio.com/content/idea/370956/allow-compare-working-copy-to-historical-version-v.html) that led to this feature. Keep sharing your ideas and issues on [Developer Community](https://developercommunity.visualstudio.com/).

The post [Compare today’s code with an earlier commit](https://devblogs.microsoft.com/visualstudio/compare-todays-code-with-an-earlier-commit/) appeared first on [Visual Studio Blog](https://devblogs.microsoft.com/visualstudio).
