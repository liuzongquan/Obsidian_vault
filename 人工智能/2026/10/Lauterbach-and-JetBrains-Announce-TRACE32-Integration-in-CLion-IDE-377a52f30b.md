---
title: "Lauterbach and JetBrains Announce TRACE32 Integration in CLion IDE"
source: "The JetBrains Blog"
category: "人工智能"
score: 62
published: "2026-10-14T17:40:12+08:00"
link: "https://blog.jetbrains.com/clion/2026/10/lauterbach-trace32-integration-in-clion/"
tags: ["TRACE32", "CLion", "嵌入式调试"]
---

# Lauterbach and JetBrains Announce TRACE32 Integration in CLion IDE

Lauterbach与JetBrains将TRACE32调试工具集成进CLion，支持硬件级调试。

[阅读原文](https://blog.jetbrains.com/clion/2026/10/lauterbach-trace32-integration-in-clion/)

## 内容

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/Untitled-design.png)

*Hoehenkirchen, Germany/Amsterdam, Netherlands — October 14, 2026 — Lauterbach and JetBrains have integrated TRACE32® debugging tools with CLion, JetBrains’ professional C and C++ tool. The integration enables embedded developers to debug applications on target hardware directly from CLion, bringing code editing, navigation, and hardware debugging into one development workflow.*

Using the Debug Adapter Protocol (DAP), the integration connects CLion to TRACE32® through the TRACE32 Debug Adapter. Developers can control execution, step through code, and inspect variables in CLion while TRACE32® handles communication with the target hardware.

Two workflows are supported. Developers can launch a new TRACE32® PowerView session from CLion, using scripts to configure the connection and initialize the target, or attach to an existing TRACE32® instance. The integration requires CLion 2026.2.4 or later, TRACE32® PowerView 09.2026 (or build 195402), and TRACE32 Debug Adapter version 0.1.2 or later. Detailed configuration examples are documented in the [Lauterbach knowledge base](https://support.lauterbach.com/kb/articles/how-to-use-clion-as-front-end-for-trace32).

Lauterbach’s broader TRACE32® portfolio supports embedded development throughout the product life cycle, from pre-silicon development and prototyping to testing and in-field analysis. The tools combine PowerView debugging and tracing software with PowerDebug and PowerTrace hardware modules, helping engineers investigate system behavior, analyze performance, and measure code coverage across a wide range of processors and embedded targets.

CLion is the professional development environment where your C/C++ and embedded teams can run their agents, verify every change before it ships, and deliver to any target – desktop, server, or embedded hardware. It helps developers understand and maintain complex codebases, with support for embedded development workflows. The TRACE32® integration extends these workflows to debugging on target hardware from within the IDE.

> *“CLion helps developers write, refactor, debug, and test C and C++ code with smart navigation and cross-platform toolchains,”* says Dr. Markus Herdin, Director of Marketing at Lauterbach GmbH. “*With this TRACE32® integration, developers can use our debugging tools to investigate application behavior on target hardware directly from CLion.”*

> “*For embedded developers, understanding the code is only part of the job. They also need to understand how it behaves on the target hardware,”* says Artemy Pestretsov, Head of C/C++ Ecosystem at JetBrains. *“Connecting TRACE32 with CLion brings those activities into the same workflow, helping developers investigate problems and verify changes in the environment where they write their code.”*

**Join a free webinar hosted by JetBrains and Lauterbach**

**on October 27, 2026, at 2:00 pm (CET) / 1:00 pm (UTC)**

**to see the integration in action.**

[Register for the Webinar](https://jb.gg/cl_lauterbach_blog)
