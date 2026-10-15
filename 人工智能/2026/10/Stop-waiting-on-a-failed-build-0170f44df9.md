---
title: "Stop waiting on a failed build"
source: "Visual Studio Blog"
category: "人工智能"
score: 68
published: "2026-10-15T22:00:50+08:00"
link: "https://devblogs.microsoft.com/visualstudio/stop-waiting-on-a-failed-build/"
tags: ["Visual Studio 2026", "构建失败停止"]
---

# Stop waiting on a failed build

Visual Studio 2026新增设置，可在首个项目构建失败后停止解决方案构建，测试中失败后等待减少约94%。

[阅读原文](https://devblogs.microsoft.com/visualstudio/stop-waiting-on-a-failed-build/)

## 内容

A project fails to compile, but the solution build keeps going. You already have an error to fix, while other projects continue using build time to tell you the solution still doesn’t build.

Visual Studio 2026 version 18.11 adds an opt-in way to stop a solution build after the first project failure. If your next step is to fix that failure and try again, you can make the build stop there too.

## Choose when the build should stop

Open **Tools > Options > Projects and Solutions > Build and Run** and enable **Stop solution build after first failure**.

When a project fails, Visual Studio stops starting queued projects and safely stops projects already building. It still reports the build as *failed*, not canceled. You don’t have to watch for the first error and manually cancel the remaining work.

This stops the solution build, not only the projects that depend on the failed project. That’s an important choice: you get back to the first problem sooner, but you don’t collect the results of every remaining project in that build.

If you prefer to see those results before you start fixing errors, leave the setting disabled. That preserves the existing behavior. You can also turn it off again on the same settings page.

## Measure the wait after a failure

In four test builds, post-failure completion time averaged 26 seconds with the setting disabled and 1.5 seconds with it enabled. That’s about a 94% reduction in the wait *after a failure*, not a claim that successful builds run 94% faster.

![Four test runs comparing build completion times with stop-on-failure disabled and enabled](https://devblogs.microsoft.com/visualstudio/wp-content/uploads/sites/4/2026/10/build-failure-timing.webp)

Your results depend on the solution and where a failure occurs. A solution with a long dependency chain or substantial parallel work can have more remaining work to stop than a small solution that finishes almost immediately anyway.

The [Developer Community request](https://developercommunity.visualstudio.com/t/Add-option-to-stop-projects-building-if/355793) describes a concrete version of this problem: a packaging project kept trying to build even after a dependency failed. The new option gives you a solution-wide stopping policy rather than requiring you to interrupt the build yourself.

## Keep the two decisions separate

This setting answers *when should a failed build stop?* It doesn’t decide which projects you build in the first place. Existing [Build and Run options](https://learn.microsoft.com/visualstudio/ide/configure-build-run-options?view=visualstudio) cover choices such as building only startup projects and dependencies when you run or debug.

Try stop-on-failure on a solution where you normally cancel the build after seeing an error. Compare that post-failure wait, then keep the policy that fits how you troubleshoot.

The post [Stop waiting on a failed build](https://devblogs.microsoft.com/visualstudio/stop-waiting-on-a-failed-build/) appeared first on [Visual Studio Blog](https://devblogs.microsoft.com/visualstudio).
