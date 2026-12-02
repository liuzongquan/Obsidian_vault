---
title: "New Bug-Fix Releases for MPS Versions 2026.2.1, 2026.1.3, 2025.3.4, 2025.2.6, and 2025.1.6"
source: "The JetBrains Blog"
category: "人工智能"
score: 60
published: "2026-12-02T20:16:12+08:00"
link: "https://blog.jetbrains.com/mps/2026/12/mps-2026-2-1-and-other-bug-fix/"
tags: ["JetBrains MPS", "Java4Shell", "漏洞修复"]
---

# New Bug-Fix Releases for MPS Versions 2026.2.1, 2026.1.3, 2025.3.4, 2025.2.6, and 2025.1.6

JetBrains为多个MPS版本发布修复更新，缓解Java4Shell严重安全漏洞并修复若干缺陷。

[阅读原文](https://blog.jetbrains.com/mps/2026/12/mps-2026-2-1-and-other-bug-fix/)

## 内容

We’ve released updates for all supported MPS versions that mitigate a critical security vulnerability (CVE-2026-114938, also known as Java4Shell). MPS 2026.2.1 and 2026.1.3 also address a security issue in the Marketplace Zip Signer library and bring several important bug fixes and improvements to the Projectional Agent Toolkit.

[DOWNLOAD MPS 2026.2.1](https://www.jetbrains.com/mps/download/)

For complete details on the Java4Shell vulnerability and the steps we’ve taken to mitigate it, please read our dedicated security blog post – [Java4Shell Vulnerability: Update Your JetBrains IDEs, ReSharper, .NET Tools, Toolbox App, and Gateway Now](https://blog.jetbrains.com/security/2026/11/java4shell-vulnerability/).

Because this issue affects the bundled JetBrains Runtime (JBR) launch configuration, it also affects standalone MPS-based RCP applications. The startup script generator in MPS has been updated to automatically include the -XX:-UseBASE64Intrinsics VM option. The MPS Instance run configuration has also been updated. If you build and distribute RCP applications, please update MPS, regenerate your build scripts, and rebuild your RCP distributions, or apply the mitigation described in the security advisory.

## MPS 2026.2.1 and 2026.1.3

In addition to the security updates, both 2026.2.1 and 2026.1.3 include:

* **Projectional Agent Toolkit improvements:**
  + New AGENTIC VIEW and IMAGE (PNG) rendering modes in print\_node, support for selecting editor hints, aligned 2D character grids for tables, and standalone HTML previews.
  + Compact project structure inspection for lower token consumption.
  + Improved discovery of concepts from libraries and other open projects.
  + Ability to update the bundled Projectional Agent Toolkit plugin directly from JetBrains Marketplace.
  + Expanded skills for the MPS Build Language (building plugins and standalone RCP IDEs).
* **Warning for isExactly with interface concepts:** MPS now warns when myNode.concept.isExactly(…) is used with an interface concept (which always evaluates to false) and offers quick-fixes to replace it with isSubConceptOf(…) or wrap the argument in asInstanceConcept(…). Long error messages in suppression intentions are now also truncated cleanly.
* **Single-pass UpdateConceptMethodCall migration:** We’ve fixed an issue where Node\_ConceptMethodCall nodes nested as arguments inside other converted calls were skipped on the first pass and required running the project migration a second time.

*Note: Remember to ask your agent to [update the MPS skills in your project](https://www.jetbrains.com/help/mps/mps-projectional-agent-toolkit.html#refreshingtheagentsconfigurationandskills) to reap the full benefits of these changes.*

## Additional fixes in MPS 2026.2.1

* **Navigation Bar restored:** We’ve fixed a packaging issue in 2026.2 that caused the Navigation Bar to be missing from the status bar and top bar.

Download MPS 2026.2.1 [here](https://www.jetbrains.com/mps/download/).  
See the full list of fixed issues [here](https://youtrack.jetbrains.com/issues?q=project:%20MPS%20Fix%20versions:%202026.2.1).

## Additional fixes in MPS 2026.1.3

(Already included in MPS 2026.2, now backported to 2026.1.3):

* **Restored *Go to Root Node* shortcut:** We’ve fixed a regression in 2026.1.2 where the default shortcut (*Cmd+O / Cmd+N* on macOS or *Ctrl+N* on Windows/Linux) opened *Go to Class* instead of *Go to Root Node*.
* **Editor and diff performance improvements:** We’ve added lazy style-cache invalidation during incremental editor updates and faster O(n log n) diff-change grouping, contributed by Sascha Lisson.
* **GitHub Copilot compatibility:** We’ve removed intellij.platform.diagnostic.telemetry.agent.extension.jar from the boot classpath to prevent a ServiceConfigurationError at startup when using the GitHub Copilot plugin (RCP authors should run *Reset Classpath and VM Options* in their build scripts).

Download MPS 2026.1.3 [here](https://www.jetbrains.com/mps/download/other/#releases-2026).  
See the full list of fixed issues [here](https://youtrack.jetbrains.com/issues?q=project:%20MPS%20Fix%20versions:%202026.1.3).

## The 2025 versions include only the security fix.

### MPS 2025.3.4

Download MPS 2025.3.4 [here](https://www.jetbrains.com/mps/download/other/#releases-2025).

### MPS 2025.2.6

Download MPS 2025.2.6 [here](https://www.jetbrains.com/mps/download/other/#releases-2025).

### MPS 2025.1.6

Download MPS 2025.1.6 [here](https://www.jetbrains.com/mps/download/other/#releases-2025).

Your JetBrains MPS team
