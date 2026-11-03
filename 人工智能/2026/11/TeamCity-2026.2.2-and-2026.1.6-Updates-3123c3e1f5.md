---
title: "TeamCity 2026.2.2 and 2026.1.6 Updates"
source: "The JetBrains Blog"
category: "人工智能"
score: 60
published: "2026-11-03T21:58:44+08:00"
link: "https://blog.jetbrains.com/teamcity/2026/11/teamcity-2026-2-2-2026-1-6-bugfix/"
tags: ["TeamCity", "2026.2.2", "Bug修复"]
---

# TeamCity 2026.2.2 and 2026.1.6 Updates

JetBrains 发布 TeamCity 2026.2.2 与 2026.1.6 修复版本，解决安全、性能及项目变更收集等缺陷。

[阅读原文](https://blog.jetbrains.com/teamcity/2026/11/teamcity-2026-2-2-2026-1-6-bugfix/)

## 内容

TeamCity On-Premises 2026.2.2 and 2026.1.6 bug-fix updates are now available. These updates resolve a significant number of issues, including security and performance issues, as well as the following bugs:

* Projects created by their parent projects’ versioned settings cannot collect new changes;
* Cloud agents cannot be matched to their related instances after a sever restart;
* Slow revision calculation for checkout rules affecting rarely changed files;
* Secondary nodes cannot retrieve the list of available security patches.

As always, we strongly recommend installing these updates, as they address security vulnerabilities and help keep your TeamCity On-Premises instance protected against potential threats.

See [TeamCity 2026.1.6 Release Notes](https://www.jetbrains.com/help/teamcity/2026.1/teamcity-2026-1-6-release-notes.html) and [TeamCity 2026.2.2 Release Notes](https://www.jetbrains.com/help/teamcity/2026.2/teamcity-2026-2-2-release-notes.html) for the complete list of resolved issues.

### **Why update?**

Staying up to date with minor releases ensures your TeamCity instance benefits from the following:

* Performance improvements.
* Better compatibility with integrations.
* Faster, more stable builds.
* Enhanced security for your workflows.

### **Compatibility**

All TeamCity bug-fix updates released for the same major version share data format. As a result, you can upgrade or downgrade within this series without the need for backup and restoration.

### **How to upgrade**

1. Use the **automatic update** feature in your current TeamCity version.
2. Download the latest version directly from the [JetBrains website](https://www.jetbrains.com/teamcity/download/).
3. Pull the updated TeamCity Docker image.

### **Need help?**

Thank you for reporting issues and providing feedback! If you have questions or run into any problems, please let us know via the [TeamCity Forum](https://teamcity-support.jetbrains.com/hc/en-us) or [Issue Tracker](https://youtrack.jetbrains.com/issues/TW).

Happy building!
