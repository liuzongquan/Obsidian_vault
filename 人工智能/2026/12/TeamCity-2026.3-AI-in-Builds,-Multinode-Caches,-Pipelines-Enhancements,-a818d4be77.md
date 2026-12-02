---
title: "TeamCity 2026.3: AI in Builds, Multinode Caches, Pipelines Enhancements, and More"
source: "The JetBrains Blog"
category: "人工智能"
score: 72
published: "2026-12-03T03:42:49+08:00"
link: "https://blog.jetbrains.com/teamcity/2026/12/teamcity-2026-3/"
tags: ["TeamCity 2026.3", "AI Agents插件", "Codex/ClaudeCode"]
---

# TeamCity 2026.3: AI in Builds, Multinode Caches, Pipelines Enhancements, and More

JetBrains发布TeamCity 2026.3，构建步骤可运行Codex与Claude Code提示，并新增多节点缓存。

[阅读原文](https://blog.jetbrains.com/teamcity/2026/12/teamcity-2026-3/)

## 内容

TeamCity 2026.3 is out! This release brings AI agents right into your builds, introduces distributed caches for multinode setups, and makes it easier to keep your server secure by installing security patches automatically.

Pipelines get new build steps, execution timeouts, and additional job tabs, while build chains now pick up pull request branches automatically.

We’ve also reworked the build Overview tab and the diff viewer, and added support for Maven 4. For the full list of what’s new in 2026.3, make sure to check out [our documentation](https://www.jetbrains.com/help/teamcity/2026.3/what-s-new-in-teamcity.html).

Let’s take a closer look at what’s new.

## AI in builds

The new [AI Agents](https://plugins.jetbrains.com/plugin/34639-ai-agents) plugin, available on JetBrains Marketplace, lets your build steps run Codex and Claude Code prompts. Use it as part of your regular build to let an AI agent analyze a failure, summarize changes, draft release notes, or perform any other task you’d normally hand to an agent.

The plugin adds two things:

* The AI Provider connection, which securely stores your credentials for OpenAI, Anthropic, LiteLLM, or JetBrains Air.
* The Codex and Claude Code build features that pass these credentials to the agent.

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/image-1_set-up-the-plugin.jpeg)

TeamCity also reports how many tokens each build consumes, so you always know how much your AI-powered builds cost.

Learn more about AI in builds in [our documentation](https://www.jetbrains.com/help/teamcity/2026.3/ai-in-builds.html).

Read also: [Run AI Builds in TeamCity](https://blog.jetbrains.com/teamcity/2026/11/run-ai-agents-in-teamcity/)

## MCP brave mode is now the default

In previous releases, we introduced [MCP tools](https://www.jetbrains.com/help/teamcity/2026.3/ai-agent-integration.html#TeamCity+MCP) that AI agents can use to interact with TeamCity. Since the `teamcity_pipeline_post`, `teamcity_pipeline_delete`, and `teamcity_rest_post` tools can edit and remove existing entities, they stayed disabled unless brave mode was explicitly enabled on your server.

Starting with 2026.3, brave mode is the default, so your AI agents can use every available MCP tool out of the box.

If you’d like to limit what your agents can do, you can switch back to safe mode. Even better, issue fine-grained access tokens that control exactly which operations are available to your agents – this is the approach we recommend.

Find more details in the [Safety Concerns](https://www.jetbrains.com/help/teamcity/2026.3/ai-agent-integration.html#Safety+Concerns) section of our documentation.

## Pipelines enhancements

Pipelines introduce a powerful new way to configure builds in TeamCity. Built on YAML and designed with full branching support, they align seamlessly with modern software development lifecycle practices.

You can define Pipelines in YAML or Kotlin DSL, or configure them in the Visual Editor and seamlessly switch between visual and code-based configuration.

We’re continuing to improve Pipelines and expand what you can do with them. Here are some highlights of what we’ve added in 2026.3:

### New build steps

Earlier releases brought .NET build steps and several build features to Pipelines. In 2026.3, the following build steps are available by default:

* [Docker](https://www.jetbrains.com/help/teamcity/2026.3/docker.html)
* [Docker Compose](https://www.jetbrains.com/help/teamcity/2026.3/docker-compose.html)
* [PowerShell](https://www.jetbrains.com/help/teamcity/2026.3/powershell.html)
* [Python](https://www.jetbrains.com/help/teamcity/2026.3/python.html)

We make build steps and features public only after they pass manual testing and verification. However, the mechanism for bringing classic build configuration elements to Pipelines is already in place.

If you need a build step that Pipelines don’t officially support yet, such as Qodana or NAnt, contact us, and we’ll help you enable it on your TeamCity instance.

### Execution timeouts

You can now cap how long a Pipeline run or an individual job may take. Use the new Execution timeout setting in the Optimizations group of Pipeline and job settings.

In addition, Pipelines now respect the default build execution timeout configured in the server’s global settings.

### Additional tabs for jobs

The Pipeline run results page now shows additional tabs for a selected job:

* Performance monitor
* Qodana
* Custom report tabs
* Allure report
* Maven build info
* Container info

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/reworked-build-overview-tab.png)

All tabs except Performance monitor are contextual: they only appear if the selected job performs the corresponding actions. For instance, the Container info tab is shown only for jobs whose steps run in Docker or Podman containers.

### Maven user settings

You can now configure [custom user settings](https://www.jetbrains.com/help/teamcity/2026.3/maven.html#MavenUserSettings) for Maven build steps in Pipelines. Just like in build configurations, you can choose a file uploaded to a parent project’s Maven settings or specify a custom path to the required file.

You can find the full list of Pipelines improvements in [our documentation](https://www.jetbrains.com/help/teamcity/2026.3/what-s-new-in-teamcity.html).

## Distributed caches for multinode setups

You can now configure Redis-compatible caches for multinode setups. Used alongside local node caches, they allow nodes to retrieve the values they need faster, without having to read them from the database.

Please note: Setting up a distributed cache will be a required step for all multinode setups starting with TeamCity 2027.2. We recommend planning for it in advance.

Learn more in [our documentation](https://www.jetbrains.com/help/teamcity/2026.3/multinode-cache-setup.html).

## Automatic security patch installation

TeamCity server administrators can now enable [automatic security patch installation](https://www.jetbrains.com/help/teamcity/2026.3/upgrading-teamcity-server-and-agents.html#Security+Patches). This way, the most critical security vulnerabilities are addressed as soon as the corresponding patches become available – no need to wait for a maintenance window.

Keep in mind that fixes for minor and moderate vulnerabilities aren’t shipped as standalone security patches. Instead, they’re bundled with regular bug-fix updates, so you’ll still need to install those manually for maximum security.

This option also exists in 2026.2.2.

## Automatic pull request branch propagation

Previously, to run a [build chain](https://www.jetbrains.com/help/teamcity/2026.3/build-chain.html) on a pull request branch, you had to add this branch to the branch specification of every configuration in the chain. Otherwise, when an upstream build ran on a pull/N branch, downstream builds that didn’t track this branch fell back to the `<default>` branch.

Starting with 2026.3, TeamCity automatically propagates the pull request branch from upstream builds to downstream ones, so you no longer need to extend the branch specification of each configuration.

This improvement currently applies to GitHub VCS roots only. We’re planning to support other VCS hosting providers in future releases.

## Maven 4 support

TeamCity now supports Maven 4, which introduces features like [subprojects](https://maven.apache.org/guides/mini/guide-multiple-subprojects-4.html), declaration of multiple source directories in POM files, and more.

Learn more in [our documentation](https://www.jetbrains.com/help/teamcity/2026.3/maven.html).

## UI improvements

Recent releases gave you plenty of ways to work with TeamCity without opening it at all – the [MCP server](https://www.jetbrains.com/help/teamcity/2026.3/ai-agent-integration.html#TeamCity+MCP), the [TeamCity CLI](https://blog.jetbrains.com/teamcity/2026/03/teamcity-cli/), and browser-based PKCE authentication. An agent working on your behalf can now drive most CI/CD tasks end to end.

That makes TeamCity AI-ready, not AI-first. A lot of work still starts with a person opening a build page to read a failure, compare a diff, or decide what to rerun. That’s why we keep refining the UI with every release. Here’s what’s changed this time.

### Reworked build Overview tab

We’ve reworked the Overview tab of finished Pipeline and build configuration runs to make it easier to navigate and read:

* All contextual sections (Changes, Deployment, Code coverage, and so on) now appear as dedicated collapsible panes with unique icons.
* The Tests pane has toggles to switch between a flat list and a tree view.
* Each test row has a *View test history* icon that opens the full run history of this test.
* Tests are now sorted by failure order by default, so the tests that failed first appear on top. Tests that have failed across multiple builds also display an “in N builds” label, highlighting recurring issues.

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/reworked-build-overview-tab-1.png)

### Improved diff viewer

We’ve also updated the diff viewer on the Changes tab:

* A side navigation bar, a difference counter, and keyboard shortcuts make it easier to go through changes and inspect them.
* A compact header and collapsible change details leave more room for the diff itself.
* Ticking the *Ignore whitespace* option no longer reloads the page.

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/improved-diff-viewer.png)

## Small improvements worth mentioning

* The *Dependencies* tab of the Build Results page now lets you search by configuration ID, not only by dependency name.
* [Matrix builds](https://www.jetbrains.com/help/teamcity/2026.3/matrix-build.html) now accept the teamcity.matrix.excludedCombinations parameter, which lets you skip specific combinations.
* The new *Do not skip in build chains* option in the general build configuration settings prevents a configuration from being skipped when only [part of its build chain](https://www.jetbrains.com/help/teamcity/2026.3/run-build-chains.html#Partial+chain+execution) runs.

## Upgrade to TeamCity 2026.3

Before upgrading, we highly recommend reading about the important changes in [the upgrade notes](https://www.jetbrains.com/help/teamcity/2026.3/upgrade-notes.html#2026.3). For the easiest and most reliable upgrade, use the [automatic update](https://www.jetbrains.com/help/teamcity/2026.3/upgrading-teamcity-server-and-agents.html#Automatic+Update).

As always, we’d love to hear your feedback. Let us know what you think about the new features in the comments below!
