---
title: "Java OpenJDK November 2026 Critical Patch Update"
source: "Microsoft for Developers"
category: "技术工程"
score: 72
published: "2026-11-19T00:58:21+08:00"
link: "https://devblogs.microsoft.com/java/java-openjdk-november-2026-critical-patch-update"
tags: ["OpenJDK", "Java4Shell", "补丁更新"]
---

# Java OpenJDK November 2026 Critical Patch Update

微软发布OpenJDK 2026年11月关键补丁，修复可导致远程代码执行的Java4Shell漏洞CVE-2026-114938。

[阅读原文](https://devblogs.microsoft.com/java/java-openjdk-november-2026-critical-patch-update)

## 内容

Hello Java customers!

We are happy to announce the latest November 2026 critical patch update release for the [Microsoft Build of OpenJDK](https://aka.ms/openjdk). Check our [release notes](https://learn.microsoft.com/java/openjdk/release-notes) page for details on fixes and enhancements or [download and install](https://aka.ms/msopenjdk-dl) the binaries today. The source code of our builds are now available on GitHub for further inspection:

* [OpenJDK 25.0.5.1](https://github.com/microsoft/openjdk-jdk25u/tree/release/jdk-25.0.5.1_2)
* [OpenJDK 21.0.13.1](https://github.com/microsoft/openjdk-jdk21u/tree/release/jdk-21.0.13.1_2)
* [OpenJDK 17.0.21.1](https://github.com/microsoft/openjdk-jdk17u/tree/release/jdk-17.0.21.1_2)
* [OpenJDK 11.0.33.1](https://github.com/microsoft/openjdk-jdk11u/tree/release/jdk-11.0.33.1_1)

## Important security update: CVE-2026-114938

This release fixes CVE-2026-114938 (Java4Shell), an OpenJDK vulnerability that can cause memory corruption and, under certain conditions, allow an unauthenticated attacker to run code remotely.

If you run an affected version of OpenJDK 17, 21, or 25, upgrade as soon as possible. These Microsoft Build of OpenJDK releases contain the fix:

* OpenJDK 25.0.5.1
* OpenJDK 21.0.13.1
* OpenJDK 17.0.21.1

Upgrading to a patched Java runtime is the primary remediation. If you can't upgrade immediately, see Microsoft's [upgrade guidance and Azure Web Application Firewall mitigations](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-java4shell-cve-2026-114938-upgrade-guidance-and-azure-waf-mitigations/4574305). These mitigations can help block known HTTP-based attacks while you update, but they do not replace patching.

For more information, see the [OpenJDK Vulnerability Advisory for November 2026](https://openjdk.org/groups/vulnerability/advisories/2026-11-17).

## Microsoft Build of OpenJDK specific updates

**Note**: The Microsoft Build of OpenJDK will end support for JDKs 11 and 17 in September of 2027. For more information, please refer to: <https://devblogs.microsoft.com/java/plan-your-java-upgrade-ahead-of-microsofts-2027-support-milestones/>

### OpenJDK 25

* Fix overflow handler so that Windows' `StackLimit` is updated when touching pages.
* Fix access violations when executing methods with large expression stacks on Windows AArch64.

### OpenJDK 21

* Fix overflow handler so that Windows' `StackLimit` is updated when touching pages.

### OpenJDK 17

* Fix overflow handler so that Windows' `StackLimit` is updated when touching pages.

### OpenJDK 11

* Fix overflow handler so that Windows' `StackLimit` is updated when touching pages.

## Summary of Upstream Updates

**[OpenJDK Vulnerability Advisory November 2026](https://openjdk.org/groups/vulnerability/advisories/2026-11-17)**

### OpenJDK 25

* [List of fixes](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20status%20in%20(Closed%2C%20Resolved)%20AND%20fixVersion%20%3D%20%2225.0.5.1%22)
* *For further details, please refer to [Oracle's page on JDK25 consolidated release notes](https://www.oracle.com/java/technologies/javase/25all-relnotes.html)*.

### OpenJDK 21

* [List of fixes](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20status%20in%20(Closed%2C%20Resolved)%20AND%20fixVersion%20%3D%20%2221.0.13.1%22)
* *For further details, please refer to [Oracle's page on JDK21 consolidated release notes](https://www.oracle.com/java/technologies/javase/21all-relnotes.html)*.

### OpenJDK 17

* [List of fixes](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20status%20in%20(Closed%2C%20Resolved)%20AND%20fixVersion%20%3D%20%2217.0.21.1%22)
* *For further details, please refer to [Oracle's page on JDK17 consolidated release notes](https://www.oracle.com/java/technologies/javase/17all-relnotes.html)*.

### OpenJDK 11

* [List of fixes](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20status%20in%20(Closed%2C%20Resolved)%20AND%20fixVersion%20%3D%20%2211.0.33.1%22)
* *For further details, please refer to [Oracle's page on JDK11 consolidated release notes](https://www.oracle.com/java/technologies/javase/11all-relnotes.html)*.

### OpenJDK 8

We continue to provide support on Azure and internally at Microsoft for OpenJDK 8 binaries of Eclipse Temurin built by the Eclipse Adoptium project. To facilitate its usage, we ship [container images of OpenJDK 8](https://mcr.microsoft.com/en-us/product/openjdk/jdk/tags) on top of Azure Linux and Ubuntu. Refer to our [documentation](https://mcr.microsoft.com/artifact/mar/openjdk/jdk/about).

* [Download the latest Temurin build of OpenJDK 8](https://adoptium.net/temurin/releases/?version=8)

#### Questions?

Contact [openjdk-support@microsoft.com](mailto:openjdk-support@microsoft.com).

#### Amplify the news!

LinkedIn: [LinkedIn post from Java at Microsoft](https://lnkd.in/p/gCr6y8DE)
