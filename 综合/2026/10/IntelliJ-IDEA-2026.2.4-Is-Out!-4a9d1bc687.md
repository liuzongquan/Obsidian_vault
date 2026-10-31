---
title: "IntelliJ IDEA 2026.2.4 Is Out!"
source: "The IntelliJ IDEA Blog"
category: "综合"
score: 60
published: "2026-10-31T00:11:52+08:00"
link: "https://blog.jetbrains.com/idea/2026/10/intellij-idea-2026-2-4/"
tags: ["IntelliJ", "2026.2.4", "Bug修复"]
---

# IntelliJ IDEA 2026.2.4 Is Out!

JetBrains发布IntelliJ IDEA 2026.2.4，修复WSL文件显示、导入优化与插件缓存等问题。

[阅读原文](https://blog.jetbrains.com/idea/2026/10/intellij-idea-2026-2-4/)

## 内容

IntelliJ IDEA 2026.2.4 is now available! You can update to this version from inside the IDE, using the [Toolbox App](https://www.jetbrains.com/toolbox-app/), or using snaps if you are a Ubuntu user. You can also download it from our [website](https://www.jetbrains.com/idea/download/).

The latest update brings the following improvements:

* Files and directories in WSL projects no longer incorrectly appear as deleted or missing when file system prefetching fails. [[IJPL-252022](https://youtrack.jetbrains.com/issue/IJPL-252022)]
* The Java onboarding tour now ensures smooth progression through its lessons. [[IJPL-250871](https://youtrack.jetbrains.com/issue/IJPL-250871)]
* Import optimization now works as expected without affecting IDE responsiveness during code formatting, saving, or committing changes. [[IJPL-249060](https://youtrack.jetbrains.com/issue/IJPL-249060)]
* The IDE starts up reliably even if the plugin cache file contains invalid data. [[IJPL-250688](https://youtrack.jetbrains.com/issue/IJPL-250688)]

For a comprehensive overview of the fixes, see the [release notes](https://youtrack.jetbrains.com/articles/IDEA-A-2100662762). If you spot any issues, let us know via the [issue tracker](https://youtrack.jetbrains.com/issues/IDEA).

Happy developing!
