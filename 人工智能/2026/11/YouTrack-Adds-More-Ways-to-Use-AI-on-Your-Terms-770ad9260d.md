---
title: "YouTrack Adds More Ways to Use AI on Your Terms"
source: "The JetBrains Blog"
category: "人工智能"
score: 74
published: "2026-11-25T19:56:27+08:00"
link: "https://blog.jetbrains.com/youtrack/2026/11/youtrack-adds-more-ways-to-use-ai-on-your-terms/"
tags: ["YouTrack", "Ask YouTrack", "MCP"]
---

# YouTrack Adds More Ways to Use AI on Your Terms

YouTrack 2026.3推出内置Agent式AI聊天Ask YouTrack，支持自选模型并简化MCP接入Claude与ChatGPT。

[阅读原文](https://blog.jetbrains.com/youtrack/2026/11/youtrack-adds-more-ways-to-use-ai-on-your-terms/)

## 内容

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/Blog-Featured-1280x720-1-1.png)

YouTrack 2026.3 introduces Ask YouTrack, a new built-in agentic AI chat, where you can ask questions in natural language and take action on tasks, tickets, and articles. You can connect your preferred AI models, and administrators can monitor token usage by user. While this release expands what you can do with AI in YouTrack, using it remains optional. Organizations that prefer to work without AI can disable it entirely.

For teams that work with Slack, the YouTrack Slack app can now use AI to create tasks from threads. We’ve also simplified MCP setup, so teams can connect YouTrack Cloud to Claude and ChatGPT directly through their respective directories, without manual configuration.

Beyond AI, discover improved planning with Whiteboards and Gantt charts, an enhanced reporter experience in YouTrack Helpdesk, and new YouTrack apps from JetBrains Marketplace.

## AI on your terms

As we shared in our [AI vision blog post](https://blog.jetbrains.com/youtrack/2026/10/ai-on-your-terms-how-we-see-ai-in-youtrack/), we believe whether and how to use AI should be your decision, not ours. YouTrack doesn’t push AI into every workflow. You can choose the capabilities that meet your needs or turn AI off entirely.

This release expands your options. Two ways to work with AI in YouTrack are already available: [MCP connections](https://www.jetbrains.com/youtrack/features/ai.html#mcp) that let you work with YouTrack from external AI tools, IDEs, and agents, and the built-in [AI Assistant](https://www.jetbrains.com/youtrack/features/ai.html#ai_assistant) that helps you summarize content and write faster. Now there’s a third: Ask YouTrack, an agentic AI chat built into YouTrack, with a choice of providers and models to fit your organization’s policies and budget.

[![](https://resources.jetbrains.com/storage/products/youtrack/video/askYT/cover_play_en-us.png)](https://resources.jetbrains.com/storage/products/youtrack/video/askYT/Ask_YouTrack_en-us.mp4)

## Ask YouTrack: Your built-in agentic AI chat

Ask YouTrack can assist you right where you work in YouTrack. It supports models from OpenAI, Anthropic, and Google, as well as local models compatible with these providers.

Because Ask YouTrack is built into the product and works directly with your YouTrack context, it uses tokens more efficiently than a setup that runs entirely through MCP. It currently supports actions involving tasks, tickets, and articles, with more capabilities coming soon.

### Manage tasks, tickets, and knowledge in one chat

**Find and organize tasks across projects**

Search across projects, get answers, and gain insights into ongoing work using natural-language prompts. For example, software teams can use Ask YouTrack to find unresolved bugs related to an upcoming release and group them by feature or subsystem. The results can then be visualized and summarized in an article for everyone involved in the release.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/askYT_overview-1.gif)

**Turn answers into work actions**

While reviewing a task, for example, managers can ask what’s holding the task up and get an answer based on the available YouTrack context. They can then switch to the full-screen chat to organize workloads, review deadlines, and reassign tasks in bulk. Chats are saved, so you can return to them later.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/askYT_chat-1.gif)

**Manage tickets and reply to customers**

Support agents working with helpdesk projects can use Ask YouTrack to find tickets by customer or request category, assess ticket status based on comment threads, send public replies to customers, or add internal comments – all without leaving the chat.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/askYT_ticket.gif)

**Find company knowledge**

Use Ask YouTrack to search your Knowledge Base and understand how teams and processes work across the company. For example, with a single prompt, colleagues can find the right person to contact, learn how things are organized, or get answers to common onboarding questions.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/askYT_article.gif)

### Use leading AI providers, your own API keys, or a custom model

On the *AI Features* page, administrators can choose OpenAI, Anthropic, or Google as their AI service provider, then select a specific model or use the recommended option. They can connect a [JetBrains AI](https://www.jetbrains.com/store/ai/?section=personal&billing=yearly) subscription, use their own provider API key (BYOK), or add a custom or locally hosted model compatible with one of the three providers. To help you get started, paid YouTrack Cloud subscriptions include a weekly allowance of AI credits.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/askYT_settings.gif)

### Keep AI usage and credit spending under control

****See how your team uses AI****

Administrators can monitor team members’ AI quota usage on the *AI Features* page. Usage for the current month is broken down by user and feature, including Ask YouTrack, AI Actions, link suggestions, and comment suggestions. Free quota usage is shown as a percentage, with a breakdown of how that quota is used across features. For paid connections, YouTrack also shows estimated costs based on usage. Paid connections show estimated costs, while free quota usage is shown as a percentage. Actual charges may vary depending on your provider’s pricing.

Built-in writing assistance – including grammar and spelling correction, text completion, and text recognition in uploaded files – remains free, does not consume quota, and runs exclusively on JetBrains infrastructure, powered by JetBrains AI.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/ai_usage-1.png)

****New AI credit pricing for YouTrack Cloud and Server****

Starting with this release, the built-in AI Assistant, which helps you summarize context and write text faster, uses a new pricing model. A limited number of AI credits are now included and replenished weekly with paid YouTrack Cloud subscriptions. YouTrack Cloud and YouTrack Server customers on free plans or with active paid subscriptions can access paid credits through a connected [JetBrains AI](https://www.jetbrains.com/store/ai/?section=personal&billing=yearly) subscription or use BYOK.

## **Expanded integrations for AI-assisted work in Slack, Claude, and ChatGPT**

### Task creation from Slack threads

The [YouTrack Slack app](https://jetbrains.slack.com/marketplace/AEJG9S4LC-youtrack) can now use AI to create tasks from threads. For example, product teams can mention *@YouTrack* in a channel to turn a conversation into a feature request and specify what the task should include. Beyond AI, the Slack app can send you direct-message notifications about task and ticket updates and show task and article previews when you share YouTrack links.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/Slack_YTapp-2.gif)

### Simpler YouTrack MCP setup for Claude and ChatGPT

In addition to [OAuth authorization](https://www.jetbrains.com/help/youtrack/cloud/model-context-protocol-server.html#prepare-oauth-access) for compatible MCP clients, you can now connect YouTrack Cloud to [Claude](https://claude.ai/directory/youtrack) and [ChatGPT](https://chatgpt.com/plugins/plugin_templated_apps_6a79a15442ac8191893c3593a38dadff) directly through their respective directories. These connections let you work with tasks, tickets, articles, and project context without configuring MCP manually. The ChatGPT connection is available for Business, Enterprise, and Edu workspaces. Users on Pro and Plus plans can connect through MCP by adding a [custom plugin](https://chatgpt.com/plugins).

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/claude_directory.gif)

If you prefer the terminal, the open-source [YouTrack CLI](https://github.com/JetBrains/youtrack-cli) is now available through package managers. Use it to manage work from the terminal, automate CI pipelines, and make AI agent workflows more token-efficient.

## **Whiteboards: Richer visuals and easier collaboration**

### Add visual context with images, frames, and lines

You can now upload or paste screenshots, mockups, and other images directly into your boards. Frames let you group related cards, tasks, and articles by project stage or arrange them in a Kanban-style layout. You can also draw lines to connect work items, with more shapes coming soon.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/wb_addobjects-3.gif)

### Clone boards and manage access

You can now clone whiteboards and reuse existing layouts for recurring planning sessions, roadmaps, or retrospectives. Whiteboards now also support keyboard shortcuts for faster editing.

New permission controls let administrators manage access to whiteboard content and settings separately. Team members can add and organize content, while only users with configuration access can change the board’s settings and sharing permissions.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/wb_clone.gif)

### Find and import content more easily

Improved search and import make it easier to find and add tasks, articles, and linked tasks directly to your boards. When you need to view tasks as a list, you can add native issue lists alongside other available YouTrack widgets.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/wb_addtasks.gif)

## **Gantt chart improvements for flexible planning**

### Plan around deadlines and milestones

We’ve improved the Gantt chart experience – from initial planning to managing ongoing work. You can now configure a chart using three planning modes. When a project has a fixed release, delivery, or customer deadline, plan backward using task end dates and estimates. For projects with more flexible timelines, schedule tasks using start dates and estimates. If you already know both dates, start with the *Start date and end date* planning mode.

As your team makes progress, add milestones to highlight approvals, releases, and other important events. Mark tasks as milestones manually or automatically based on a field value or tag. You can also display selected custom fields, tags, and assignees for each task directly on the Gantt chart.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/gantt.gif)

### Navigate daily work and long-term plans

During project reviews, you can now jump to the current date to compare ongoing work with upcoming deadlines. Pan across the schedule and zoom between a detailed weekly view all the way out to  monthly, quarterly, and yearly overviews.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/gantt_scroll.gif)

## **Improved reporter experience in YouTrack Helpdesk**

More customers who already use YouTrack to manage projects and maintain documentation are also adopting YouTrack Helpdesk for support requests. Based on highly requested features, we’re continuing to improve YouTrack Helpdesk and making it easier to migrate from Zendesk, Trengo, and other helpdesk platforms. This release focuses on enhancing the experience for your reporters, including external customers and internal service desk users.

### Send attachments in email notifications

Email notifications can now include files attached to tickets, tasks, and comments. Reporters can open screenshots, receipts, equipment photos, and other supporting materials directly from their email inboxes without opening the ticket in YouTrack. If you restrict a file’s visibility, only users with access will receive it by email. Files larger than 10 MB are included as links.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/hd_attach.gif)

### Manage email notifications for reporters

Administrators can now choose which built-in notifications reporters receive in each helpdesk project, reducing unnecessary emails. They can disable notifications for ticket creation, new public comments, and automated ticket reminders. For example, reporters can get an email when an agent replies in a public comment, but not when an agent creates a ticket on their behalf.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/hd_notification.gif)

### Set up new email channels faster

Administrators can now reuse an existing mailbox server to add another email channel without configuring the connection again. This is useful when Helpdesk expands to more products, departments, or service teams. We have also improved the email channel setup interface.

## **New YouTrack apps and developer updates**

### Develop YouTrack apps with AI agents

We’ve released the [YouTrack Apps Agent Skill and an updated CLI](https://github.com/JetBrains/youtrack-apps/blob/main/skills/README.md) for a smoother development experience with AI agents. You can build YouTrack apps and workflow rules directly in your IDE instead of relying only on the built-in editor. An agent can draft an app in minutes and keep its code in Git, while the CLI uploads it directly to the target YouTrack instance and project. This helps app developers deliver customizations and integrations for their own teams or clients several times faster.

See how it works in this hands-on example from the [YouTrack Reddit community](https://www.reddit.com/r/YouTrack/comments/1wuvge8/how_to_write_youtrack_apps_with_the_apps_skill/), or hear from msp AG, an Honored YouTrack App Creator, about their experience building apps with AI agents. Read the [msp AG case study](https://www.jetbrains.com/youtrack/customers/msp-ag/) to learn how the team replaced Jira add-ons with custom YouTrack apps after migrating to YouTrack.

> “Building apps for YouTrack requires detailed knowledge of the YouTrack API and architectural planning, plus general technical understanding, but not necessarily deep programming knowledge. As a vibe coder, I managed to do most of this myself with some support from developers, and many tasks can be handled with Cursor, Windsurf, Junie, or other coding agents.”

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/Try-first.png)

**Julian Radünz**
Team Lead, Professional Services, MSP AG

### Discover new apps from YouTrack Certified Partners and independent developers

The number of YouTrack apps on [JetBrains Marketplace](https://plugins.jetbrains.com/youtrack_app) has almost doubled in just over half a year. Some apps add entirely new capabilities to YouTrack, while others make everyday work easier with smaller enhancements. Most apps are free, with paid options available for teams that need more advanced functionality.

**Plan team capacity and project timelines**

[**Panorama**](https://plugins.jetbrains.com/plugin/32791-panorama) **by twenty20** adds professional resource and capacity planning to a dedicated page in YouTrack. View your team’s workload on a timeline, compare planned hours with available capacity, and reschedule tasks by dragging and dropping them. The app is free during Early Access.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/panorama.gif)

[**Calendar**](https://plugins.jetbrains.com/plugin/34533-calendar) **by twenty20** gives you a personal calendar in YouTrack to organize your project activity by date. Choose which projects and sprints from Agile boards to include. You can even switch between day, week, month, and year views.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/calendar.gif)

[**Sprint Capacity Planner**](https://plugins.jetbrains.com/plugin/33024-sprint-capacity-planner) **by Nikita Koval** lets managers plan sprints around each person’s availability, drag and drop tasks from the backlog to assign them to team members, and create a new sprint in one click.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/capplanner.gif)

[**One Roadmap**](https://plugins.jetbrains.com/plugin/34148-one-roadmap) **by Alex Basis** lets you plan project work on a timeline by week, month, or quarter. Project managers can map existing date fields to the timeline and schedule tasks that don’t have exact dates yet.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/roadmap-2.gif)

**Manage checklists and personal productivity**

[**Checklists for YouTrack**](https://plugins.jetbrains.com/plugin/32118-checklists-for-youtrack) **by Appfero** turns recurring steps into reusable checklists for tasks and articles. Start with built-in templates or create your own, mark key steps as required, and keep tasks unresolved until their checklists are complete. This paid app includes a free 30-day trial.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/checklists.gif)

[**Checklist Pro for YouTrack**](https://plugins.jetbrains.com/plugin/33420-checklist-pro-for-youtrack) **by Checklist Pro Labs** gives each issue type, such as *Task* or *Bug*, its own checklist with required steps. The corresponding template is then automatically applied to new issues of the same type.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/checklistpro.gif)

[**Real Quick Notes**](https://plugins.jetbrains.com/plugin/32068-real-quick-notes) **by J&J Ideenschmiede** lets you keep quick notes, reminders, and to-dos directly on your YouTrack dashboard. The widget automatically saves everything you type.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/realqnotes.gif)

[**Configurable Issue List**](https://plugins.jetbrains.com/plugin/32810-configurable-issue-list) **by Testcase** lets you organize and access issues directly from your dashboard with the *Dynamic Issue Table* widget. Use a saved search or type in your own query. You can also choose which columns to display and filter the results.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/confissuelist.gif)

**Enhance task content with custom field layouts, warnings, and more**

[**Fieldwise**](https://plugins.jetbrains.com/plugin/34538-fieldwise) **by twenty20** helps you organize long lists of custom fields more conveniently by arranging them into groups, tabs, and columns. Project admins can drag and drop fields to customize the layout, while team members edit values in place.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/fieldwise.gif)

[**Fields+**](https://plugins.jetbrains.com/plugin/32478-fields-) **by Medeu IT** keeps key task details in view by showing the fields that matter most, such as priority, state, and assignee, right below the task summary. The free version uses one shared field list across all selected projects.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/fieldsp.gif)

[**Lock**](https://plugins.jetbrains.com/plugin/34390-lock) **by Marcus Christensson** protects resolved tasks and Knowledge Base content from further edits by making them read-only until someone reopens the task or unfreezes the article.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/lock.gif)

[**Callouts**](https://plugins.jetbrains.com/plugin/34242-callouts) **by Maksim Fedorov** makes warnings, tips, and key notes stand out in tasks and articles by writing GitHub-style alerts or using an editor toolbar.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/callouts.gif)

[**Diffyt**](https://plugins.jetbrains.com/plugin/34336-diffyt) **by Marcus Christensson** lets you compare any two versions of a task or article line by line to see exactly what changed.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/diffyt.gif)

**Track time and report on workloads**

[**Effort Level Monitor**](https://plugins.jetbrains.com/plugin/32429-msp-effort-level-monitor) **by msp AG** lets you know when a task takes longer than expected. Set time thresholds for each project, track logged time by effort level, and notify stakeholders with templated comments.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/effortlevel.gif)

[**Adeptask Time Tracker**](https://plugins.jetbrains.com/plugin/32617-adeptask-time-tracker) **by Adeptask** lets you track time across several tasks with one-click timers that pause automatically when you start tracking another work activity. The app is free for up to 10 users, with a free 30-day trial available.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/atimetracker-1.gif)

[**Adv.Weekly Report**](https://plugins.jetbrains.com/plugin/32778-adv-weekly-report) **by mag1.cc** lets you review your work week by week. Split a YouTrack search into calendar weeks on your dashboard and export weekly data to Excel for your status reports.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/wreport.gif)

**Enhance YouTrack administration capabilities**

[**Instance Insights**](https://plugins.jetbrains.com/plugin/34404-instance-insights) **by Ninjaneers GmbH** gives administrators a score out of 100 showing how well their instance has held up over time. The report can be exported or displayed on a dashboard.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/iinsights.gif)

[**Who Can Do What**](https://plugins.jetbrains.com/plugin/34406-who-can-do-what) **by Ninjaneers GmbH** lets administrators see who holds which permissions across every project, group, and role. A dedicated YouTrack page lets them review access, mark permissions that should be removed, and export the results for an audit.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/whocandowhat.gif)

[**Adv.KVStore**](http://plugins.jetbrains.com/plugin/31228-adv-kvstore) **by mag1.cc** lets you store settings, cached results, and sync state globally or per project through an HTTP API. Save data between app and workflow runs.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/kvstore.gif)

## Other enhancements

This release also brings improvements to the Notification Center, user profile and administration pages, time-tracking controls, and app configuration and management.

Check out the [release notes](https://youtrack.jetbrains.com/release-notes?q=%23JT+%23Resolved+Released+in+build%3A+2026.3.20641&title=YouTrack+2026.3.20641+Release+Notes) for the full technical details and a comprehensive list of this release’s bug fixes and improvements. For more details on configuring the latest features, see the [documentation](https://www.jetbrains.com/help/youtrack/).

If you use YouTrack Cloud, you’ll automatically be upgraded to YouTrack 2026.3 in accordance with our [Maintenance Calendar.](https://www.jetbrains.com/help/youtrack/cloud/youtrack-cloud-maintenance-calendar.html)

If you have an active YouTrack Server subscription, you can [upgrade](https://www.jetbrains.com/youtrack/download/get_youtrack.html#section=server) to YouTrack 2026.3 today.

If you don’t have an active YouTrack subscription, you can use the [free YouTrack](https://www.jetbrains.com/youtrack/download/get_youtrack.html#section=cloud) for up to 10 users to test out the new version before you commit to buying!

For more information about the licensing options available for YouTrack, please visit our [Buy page](https://www.jetbrains.com/youtrack/buy).

*Your YouTrack team*
