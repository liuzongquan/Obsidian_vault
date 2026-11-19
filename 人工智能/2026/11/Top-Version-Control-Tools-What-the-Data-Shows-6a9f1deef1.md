---
title: "Top Version Control Tools: What the Data Shows"
source: "The JetBrains Blog"
category: "人工智能"
score: 62
published: "2026-11-19T18:52:13+08:00"
link: "https://blog.jetbrains.com/teamcity/2026/11/top-version-control-tools/"
tags: ["版本控制", "GitHub占比", "JetBrains报告"]
---

# Top Version Control Tools: What the Data Shows

JetBrains开发者生态报告显示90.7%开发者使用Git，56%在工作中使用GitHub。

[阅读原文](https://blog.jetbrains.com/teamcity/2026/11/top-version-control-tools/)

## 内容

According to the *[JetBrains Developer Ecosystem Report 2026](https://devecosystem.jetbrains.com/)*, GitHub is the most popular place to host code. It is used by 85.1% of developers for personal projects and by 56.0% for professional projects.

GitLab ranks second in both groups, but the gap is much smaller among those hosting professional projects there.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/best-vcs-2026-social.png)

That difference is a useful starting point for choosing a platform. A service you use for a side project may also work well for your team. At work, though, the decision involves more people and more requirements: code reviews, access policies, existing tools, and the way you build and release software.

Below, we look at what the survey tells us about those choices, compare the main platforms, and explain where smaller services fit. We also take a separate look at game development, where a repository can contain as much artwork and audio as source code.

Developer Ecosystem 2026

Version control in 2026 at a glance

Share of developers, weighted survey results

**90.7%**regularly use Git. SVN is a distant second at 5.9%.

**56.0%**use GitHub at work; GitLab follows with 31.3%.

**66.5%**run version control operations from their IDE or editor, exactly as many as use the terminal.

Source: JetBrains Developer Ecosystem Survey 2026. Base: developers asked about team tools, n = 4,519.

## Version control and repository hosting

Version control keeps a history of your code, so you can see what changed and go back to an earlier version. A hosting platform such as GitHub or GitLab gives your team a shared place for that code, together with reviews, permissions, and other collaboration tools.

Most platforms covered in this article work with Git, and the survey shows why: 90.7% of developers use Git, while Subversion is down to 5.9%. Perforce and Unity Version Control offer different systems for managing code and project files.

Developer Ecosystem · 2025 vs. 2026

Git is still the default

Which version control system(s) do you regularly use, if any? (Multiple answers allowed)

* 2025
* 2026

Git

91.5%

90.7%−0.8

Apache Subversion (SVN)

7.2%

5.9%−1.3

Azure DevOps Server (TFVC)

4.0%

4.6%+0.6

Perforce

0.6%

1.4%+0.8

Mercurial

1.4%

1.4%+0.0

Helix Core (Perforce Helix)

0.9%

1.0%+0.1

Concurrent Versions System (CVS)

1.5%

not asked in 2026

Plastic SCM

0.3%

not asked in 2026

Source: JetBrains Developer Ecosystem Surveys 2025 (n = 2,877) and 2026 (n = 4,519), weighted. Dark badges mark year-over-year changes that are statistically significant at the 95% level; grey ones are within the margin of error.

Version control systems used, 2025 vs. 2026, share of developers

| System | 2025 | 2026 |
| --- | --- | --- |
| Git | 91.5% | 90.7% |
| Apache Subversion (SVN) | 7.2% | 5.9% |
| Azure DevOps Server (TFVC) | 4.0% | 4.6% |
| Perforce | 0.6% | 1.4% |
| Mercurial | 1.4% | 1.4% |
| Helix Core (Perforce Helix) | 0.9% | 1.0% |
| Concurrent Versions System (CVS) | 1.5% | not asked |
| Plastic SCM | 0.3% | not asked |

## Top 10 version control system tools

Developer Ecosystem 2026

### Where developers host code, at work and for personal projects

| Tool | Professional use | Personal use | Best suited for |
| --- | --- | --- | --- |
| GitHub | 56.0% | 85.1% | Git collaboration and outside contributors |
| GitLab | 31.3% | 15.0% | Repository hosting and CI/CD together |
| Bitbucket | 11.4% | 4.8% | Teams working in Jira |
| Azure DevOps / Azure Repos | 11.4% | 3.8% | Teams using Azure DevOps |
| Perforce P4 / Helix Core | 1.0% | 0.2% | Large binary files and game assets |
| AWS CodeCommit | 2.0% | 1.2% | AWS access and infrastructure integration |
| Gitea | ~0.4% | ~0.6% | Running your own Git hosting |
| Forgejo | ~0.1% | ~0.9% | Community-governed Git hosting |
| Codeberg | 0 mentions | ~1.2% | Hosting free software projects |
| SourceForge | 0.3% | 0.3% | Public projects and release downloads |

Source: JetBrains Developer Ecosystem Survey 2026. Figures without a symbol are weighted survey results; the ~ symbol marks a rough estimate from free-text answers. This table is a shortlist for comparison. You can find full source details at the end of this article.

## What stands out in the 2026 results

### GitLab is much more competitive in workplace settings

GitHub’s lead is particularly large for personal projects: 85.1% use it, compared with 15.0% for GitLab. At work, the figures are 56.0% and 31.3%, respectively. GitHub goes from having almost six times GitLab’s usage to less than twice its usage.

Developer Ecosystem 2026

Repository hosting: at work vs. personal projects

Which repository-hosting services do you use in your company / for your personal or side projects? (Multiple answers allowed)

* At work
* Personal projects

GitHub

56.0%

85.1%

GitLab

31.3%

15.0%

Bitbucket

11.4%

4.8%

Azure DevOps

11.4%

3.8%

Perforce P4 / Helix Core

1.0%

0.2%

Other self-hosted / internal service

10.1%

6.0%

Other cloud-based service

5.1%

2.9%

Source: JetBrains Developer Ecosystem Survey 2026, weighted. At work n = 4,519; personal projects n = 3,280 (asked only of developers with personal or side projects).

Repository-hosting services used at work and for personal projects, 2026, share of developers

| Service | At work | Personal projects |
| --- | --- | --- |
| GitHub | 56.0% | 85.1% |
| GitLab | 31.3% | 15.0% |
| Bitbucket | 11.4% | 4.8% |
| Azure DevOps | 11.4% | 3.8% |
| Perforce P4 / Helix Core | 1.0% | 0.2% |
| Other self-hosted / internal service | 10.1% | 6.0% |
| Other cloud-based service | 5.1% | 2.9% |

For a public project, GitHub’s familiarity can be an advantage. Contributors may already have accounts and know the pull request workflow. A team choosing a shared development platform has more to consider, including where the service can run and how code review connects to builds and releases.

GitLab deserves a closer look in that comparison than the personal-project figures alone would suggest.

### The rest of the development setup matters

GitLab’s professional usage is more than double its personal-project usage. For Azure DevOps, it’s three times as high. Bitbucket also has stronger workplace adoption.

The appeal goes beyond code hosting. GitLab brings repositories and CI/CD together, Bitbucket connects with Jira, and Azure Repos works alongside Azure Boards and Azure Pipelines.

For teams already using these tools, those connections can matter more than where individual developers keep their side projects.

**Further reading:** [Bamboo End of Life: How to Prepare and Choose the Right CI/CD Replacement](https://blog.jetbrains.com/teamcity/2026/06/bamboo-end-of-life/)

### Bitbucket is losing ground, while GitHub grows for personal projects

Comparing 2025 and 2026 using the same question wording shows one clear shift. Bitbucket’s workplace share fell from 13.7% to 9.1%, and its personal-project share halved from 6.2% to 3.0%. Both drops are statistically significant.

Over the same period, GitHub’s share for personal projects grew from 83.2% to 86.3%, while GitLab’s numbers stayed within the margin of error.

This year-over-year comparison uses the question that kept its 2025 wording, so its 2026 figures differ slightly from the main table above.

Developer Ecosystem · 2025 vs. 2026

Version control services, 2025 vs. 2026

Which version control service(s) do you regularly use? (Same question wording in both years. Multiple answers allowed)

* 2025
* 2026

At workPersonal projects

GitHub

56.3%

56.7%+0.4

GitLab

33.2%

31.1%−2.1

Bitbucket

13.7%

9.1%−4.6

Azure DevOps Server

8.9%

10.0%+1.1

AWS CodeCommit

2.1%

2.0%−0.1

Perforce / Helix Core

1.1%

1.7%+0.6

JetBrains Spacediscontinued

1.6%

0.5%−1.1

SourceForge

0.4%

0.3%−0.1

Custom tool

3.4%

4.7%+1.3

GitHub

83.2%

86.3%+3.1

GitLab

18.0%

15.4%−2.6

Bitbucket

6.2%

3.0%−3.2

Azure DevOps Server

3.7%

2.6%−1.1

AWS CodeCommit

1.6%

1.2%−0.4

JetBrains Spacediscontinued

1.5%

0.7%−0.8

SourceForge

0.8%

0.3%−0.5

Perforce / Helix Core

0.4%

0.5%+0.1

Custom tool

1.1%

2.2%+1.1

Source: JetBrains Developer Ecosystem Surveys 2025 and 2026, weighted. At work: n = 2,877 (2025), 4,519 (2026). Personal: n = 2,877 (2025), 3,280 (2026). Badges show the change in percentage points. Dark badges mark year-over-year changes that are statistically significant at the 95% level; grey ones are within the margin of error. Perforce and Helix Core were separate options and are summed here (respondents may have picked both).

Version control services used at work and for personal projects, 2025 vs. 2026, share of developers

| Service | At work 2025 | At work 2026 | Personal 2025 | Personal 2026 |
| --- | --- | --- | --- | --- |
| GitHub | 56.3% | 56.7% | 83.2% | 86.3% |
| GitLab | 33.2% | 31.1% | 18.0% | 15.4% |
| Bitbucket | 13.7% | 9.1% | 6.2% | 3.0% |
| Azure DevOps Server | 8.9% | 10.0% | 3.7% | 2.6% |
| AWS CodeCommit | 2.1% | 2.0% | 1.6% | 1.2% |
| Perforce / Helix Core | 1.1% | 1.7% | 0.4% | 0.5% |
| JetBrains Space | 1.6% | 0.5% | 1.5% | 0.7% |
| SourceForge | 0.4% | 0.3% | 0.8% | 0.3% |
| Custom tool | 3.4% | 4.7% | 1.1% | 2.2% |

### Lower adoption doesn’t mean less useful

A tool’s overall adoption doesn’t necessarily reflect how well that tool suits a particular team’s needs. For example, in the responses to questions about general hosting, Perforce accounts for just 1.0% of professional use. In the separate game development question, it appears at 4.3%, while Unity Version Control is at 6.7%.

These adoption numbers may seem low, but ultimately teams choose these tools because of the specific files and workflows they support. ‘Popularity’ doesn’t tell the whole story, because a less popular tool may still excel within its own niche use cases. It all just depends on how your team actually works with assets.

VCS tools for game teams

### General hosting vs. the game development question

| Tool | General hosting (at work) | Game dev question | Why it fits game teams |
| --- | --- | --- | --- |
| Perforce P4 / Helix Core | 1.0% | 4.3% | Centralized versioning tuned for large binary assets and locking |
| Unity Version Control | — | 6.7% | Built for art-heavy Unity projects and mixed code/asset teams |
| Git (GitHub / GitLab) | 56.0% / 31.3% | 68.2% / 23.0% | Strong for code, weaker for very large binary game assets |

Unity Version Control was not an option in the general hosting question.

The same applies to Gitea, Forgejo, and Codeberg. Their smaller numbers give them less visibility in an overall ranking, but they offer different ways to host Git projects, including running your own service or using a nonprofit provider. Those are meaningful choices for developers who care about how their hosting is operated.

## How to choose a hosting platform for your team

When trying out an unfamiliar platform, start by making a normal change to one of your projects. For example, a developer pushes code, opens a review, waits for the build, and merges the change. Someone else may need to approve it, or a policy may require a particular test to pass.

Ideally, you’d see how well a platform supports that entire process before making a decision about its suitability.

Evaluation checklist

### What to compare during a trial

| What to compare | What it means in practice |
| --- | --- |
| Code reviews | Can you find reviewers, discuss changes, and require the right approvals before a merge? |
| Hosting and access | Can the service run where you need it, and can you manage access through your existing accounts and policies? |
| Repository and asset size | How long do developers and build agents wait for files, and what happens as storage grows? |
| Integrations | Do issues, pull requests, builds, and results stay connected across your tools? |
| Total cost | What will you pay for the service, storage, downloads, and the time spent running it? |

Try these tasks with a real repository. A small demo project won’t tell you much about cloning years of history, fetching large assets, or starting several builds at once. It is also worth checking the exact plan you would use: Review rules and administration features can differ between free and paid editions.

Also check how the platform fits the tools your developers already use day to day. In the survey, developers were just as likely to run version control operations from their IDE as from the terminal (66.5% each), and 38.3% used the hosting platform’s web interface.

Developer Ecosystem 2026

The IDE is as common as the terminal for Git work

Which tools do you usually use for version control operations? (Multiple answers allowed)

Terminal / command line

66.5%

IDE or code editor

66.5%

Hosting service web interfacee.g. GitHub, GitLab

38.3%

Dedicated VCS GUI app

15.2%

None

3.4%

Source: JetBrains Developer Ecosystem Survey 2026, weighted. n = 4,518.

Tools used for version control operations, 2026, share of developers

| Tool | Share of developers |
| --- | --- |
| Terminal / command line | 66.5% |
| IDE or code editor | 66.5% |
| Hosting service web interface (e.g. GitHub, GitLab) | 38.3% |
| Dedicated VCS GUI app | 15.2% |
| None | 3.4% |

**Further reading:** [How To Choose a CI/CD Tool](https://blog.jetbrains.com/teamcity/2023/08/how-to-choose-cicd-tool/)

## Cloud hosting or running the service yourself

Choosing a platform also means deciding who runs it. GitHub, GitLab, and Gitea offer cloud-based and self-hosted options. You can also run Forgejo yourself or use Codeberg’s hosted service.

Cloud hosting means less maintenance for your team. Self-hosting gives you more control over access and storage, but your team handles updates, backups, and recovery. Factor in that time and cost, even if the software is free.

Self-hosting is a popular choice at work. About one in three developers (34.9%) report self-hosted repositories in their company, and 18.1% describe a hybrid setup. For personal projects, the cloud is the clear default at 68.6%.

Developer Ecosystem 2026

At work, one in three developers uses self-hosted repositories

How are your code repositories hosted? (Multiple answers allowed, so bars can exceed 100%)

* Cloud-based
* Self-hosted / on-premises
* Hybrid
* Not sure

At work

51.9%

34.9%

18.1%

Personal

68.6%

20.7%

16.4%

Source: JetBrains Developer Ecosystem Survey 2026, weighted. At work n = 4,519 (cloud 51.9%, self-hosted 34.9%, hybrid 18.1%, not sure 4.9%); personal n = 3,280 (cloud 68.6%, self-hosted 20.7%, hybrid 16.4%, not sure 3.3%). Segment widths are proportional to each share.

How code repositories are hosted, 2026, share of developers

| Hosting model | At work | Personal projects |
| --- | --- | --- |
| Cloud-based | 51.9% | 68.6% |
| Self-hosted / on-premises | 34.9% | 20.7% |
| Hybrid | 18.1% | 16.4% |
| Not sure | 4.9% | 3.3% |

## Version control hosting platforms compared

The main platforms cover many of the same basics. Their differences become clearer when you look at who will use them, which tools they connect to, and how much of the setup your team wants to manage.

### GitHub

**Hosting:** Cloud, with GitHub Enterprise Server for self-hosted installations.

[GitHub](https://docs.github.com/en/enterprise-cloud@latest/admin/overview/about-github-for-enterprises) is a natural starting point for a Git hosting shortlist. It brings code, pull requests, issues, and automation into a familiar interface. For projects that accept outside contributions, using a platform contributors already know can make participation easier. Organizations can also choose Enterprise Server when they need to run their own instance.

* **Best for:** Teams that want a familiar Git workflow and a wide choice of integrations.
* **Strengths:** Pull request collaboration, repository rules, required checks, and apps and APIs for connecting other tools.
* **Keep in mind:** Check which controls are included in your plan, especially for private repositories. Include large-file storage and downloads in the cost estimate.

### GitLab

**Hosting:** GitLab.com, GitLab Self-Managed, and GitLab Dedicated.

GitLab is worth considering when a team wants repository hosting and delivery tools in the same place. A merge request can bring the discussion and pipeline results together, while the [deployment options](https://docs.gitlab.com/subscriptions/choosing_subscription/) let the team choose who operates the service.

* **Best for:** Teams evaluating repositories, code review, and CI/CD together.
* **Strengths:** Merge requests, integrated pipelines, and a choice of cloud-based or self-hosted deployment.
* **Keep in mind:** Some review controls, including required approval rules, depend on the subscription tier. A self-managed installation also needs ongoing administration.

### Bitbucket

**Hosting:** Bitbucket Cloud and Data Center options for existing self-managed customers.

[Bitbucket](https://bitbucket.org/) is most appealing to teams who already use Jira. Its [integration](https://support.atlassian.com/jira-cloud-administration/docs/integrate-bitbucket-with-jira/) links work items with branches, commits, and pull requests, so users can track a task without manually collecting links from several tools. The benefit is twofold: the team gets a place to host their repositories *and* a tighter connection between code development and their existing workflows.

* **Best for:** Teams that already organize development work in Jira.
* **Strengths:** Pull request reviews and links between planned work, code changes, and build or deployment information.
* **Keep in mind:** Cloud and Data Center are different offerings. Check the available deployment and licensing path before planning a new installation or migration.

### Azure DevOps and Azure Repos

**Hosting:** Azure DevOps Services in the cloud and Azure DevOps Server on your own infrastructure.

[Azure Repos](https://learn.microsoft.com/en-us/azure/devops/repos/get-started/what-is-repos?view=azure-devops) is a straightforward option to consider if your team already uses Azure DevOps. Git repositories work with pull requests and [branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops), including reviewer and build requirements. It also supports Team Foundation Version Control, or TFVC, for teams maintaining that setup.

* **Best for:** Organizations already using Azure DevOps for work tracking and builds.
* **Strengths:** Branch policies, pull requests, and connections with the wider Azure DevOps toolset.
* **Keep in mind:** Decide whether the project needs Git or TFVC and whether the service will run in the cloud or on your infrastructure. Those choices affect the tools and administration involved.

### Perforce P4 (formerly Helix Core)

**Hosting:** Self-hosted installations and P4 Cloud.

[Perforce P4](https://www.perforce.com/products/p4) deserves a place on the shortlist when large shared assets are a central part of the project. It supports file locking, streams, and [workspaces](https://help.perforce.com/helix-core/server-apps/p4v/current/Content/P4V/using.workspaces.html) that control which project files each person needs. For a game team, these can be more relevant than having the same review interface as a typical web project.

* **Best for:** Teams working with large binary files and shared game or design assets.
* **Strengths:** Exclusive file locking, configurable workspaces, and integrations with game development tools.
* **Keep in mind:** Moving from Git changes how people work with version control. Include artists, developers, and build engineers in the trial so that you test the whole workflow.

### Gitea

**Hosting:** Open-source self-hosted software, with managed and enterprise offerings.

[Gitea](https://about.gitea.com/) combines Git hosting with pull requests, issues, packages, and automation. It is an option for teams who want to run their own Git service while keeping a familiar way to review and discuss changes. [Gitea Actions](https://docs.gitea.com/usage/actions/overview/) adds CI/CD through separate runners, and external build integrations can be part of the setup too.

* **Best for:** Teams that want to run their own Git hosting service.
* **Strengths:** Repository collaboration, package hosting, and automation in the same installation.
* **Keep in mind:** Someone still needs to maintain the service. If you plan to reuse GitHub Actions workflows, test them: Gitea describes its implementation as mostly compatible.

### Forgejo

**Hosting:** Self-hosted software, also available through public hosting providers.

[Forgejo](https://forgejo.org/) offers a community-developed alternative for hosting Git projects. It grew out of Gitea and has [followed its own development path since 2024](https://forgejo.org/2024-02-forking-forward/). A team can run it directly or use a provider that operates it. That choice matters: the same software can come with different support, storage, and service policies depending on who runs it.

* **Best for:** Developers who want a community-governed Git forge.
* **Strengths:** Pull requests, issues, and [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/), with control over a self-hosted installation.
* **Keep in mind:** Choose the hosting provider as carefully as the software. Existing automation may need changes when moving from GitHub Actions or Gitea.

### Codeberg

**Hosting:** Nonprofit hosted service powered by Forgejo.

[Codeberg](https://docs.codeberg.org/getting-started/what-is-codeberg/) is a useful option for free and open-source projects that want a community-operated service without running a server themselves. It uses Forgejo, but choosing Codeberg is a hosting decision as well as a software decision. The service is built around supporting free software, rather than selling general-purpose private repository hosting.

* **Best for:** Free and open-source projects looking for a nonprofit hosting provider.
* **Strengths:** Hosted Git collaboration through Forgejo, without the work of maintaining your own instance.
* **Keep in mind:** Read the [project and resource policies](https://docs.codeberg.org/getting-started/faq/). Codeberg is not intended for private commercial projects, and larger storage or CI needs may require a request.

## Five more platforms worth considering

### AWS CodeCommit

[AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/) is most useful for teams who want repository access to fit their AWS accounts, network setup, and audit tooling. AWS reopened the platform to new customers in November 2025. It is worth a look for that integration, while the review process and day-to-day developer experience still need to suit your team.

### SourceForge

[SourceForge](https://sourceforge.net/create/) combines Git, Mercurial, and Subversion hosting with issue tracking and software downloads. This makes it relevant to public projects that need to distribute releases as well as share source code. For those projects, the download experience is part of the product choice too.

### Gitee

[Gitee](https://gitee.com/) serves the Chinese developer ecosystem with Git hosting, code review, project collaboration, and CI/CD. It belongs in the comparison when those communities or workflows are important to the project. Check the tools and access your contributors will need, including people working from other locations.

### Gogs

[Gogs](https://gogs.io/getting-started/introduction) focuses on simple Git hosting with low resource requirements. It can run as a standalone program or in a container. It is worth considering if your team can get by with a lightweight self-hosted service. Compare its review and authentication options with your actual requirements.

### SourceHut

[SourceHut](https://sourcehut.org/) takes a different approach to collaboration, with Git and Mercurial hosting, mailing lists, CI, and email-based patch reviews. It’s suitable for projects that already have this workflow. If your team is used to web-based pull requests, start by trying the review process.

## Why game development needs its own approach

Games include much more than code. A project can contain textures, models, animation, audio, and large scene files. Developers and artists need to share those files without overwriting each other’s work, and the build machines need to fetch them in time to produce the next playable version.

That changes what matters in version control. Changes to a source file can often be merged. Changes to a binary asset may be much harder to combine, so developers need a way to see who is working on it and prevent conflicting edits. Decisions about VCS tools also have to factor in file locking and the tools the artists are using.

Game developers · 2025 vs. 2026

Version control in game development

Which version control tools do you or your team use? (Multiple answers allowed)

* 2025
* 2026

GitHub

72.7%

68.2%−4.5

GitLab

24.9%

23.0%−1.9

Self-hosted Gitnew option in 2026

not asked in 2025

20.4%

Unity Version Controlformerly Plastic SCM

6.7%

6.7%+0.0

Bitbucket

10.2%

6.2%−4.0

Apache Subversion (SVN)

5.2%

5.5%+0.3

Perforce P4 / Helix Core

5.8%

4.3%−1.5

Azure Repos / DevOps Services

5.4%

4.2%−1.2

Azure DevOps Server

6.7%

4.2%−2.5

Giteanew option in 2026

not asked in 2025

3.8%

AWS CodeCommitnew option in 2026

not asked in 2025

2.9%

Source: JetBrains Developer Ecosystem Surveys 2025 (n = 1,972) and 2026 (n = 1,473), game developers, weighted. 2026 added “Self-hosted / Git”, Gitea and AWS CodeCommit as options, which may pull answers away from other options, so read small year-over-year changes with caution. Dark badges mark year-over-year changes that are statistically significant at the 95% level; grey ones are within the margin of error.

Version control tools used by game developers, 2025 vs. 2026, share of game developers

| Tool | 2025 | 2026 |
| --- | --- | --- |
| GitHub | 72.7% | 68.2% |
| GitLab | 24.9% | 23.0% |
| Self-hosted Git | not asked | 20.4% |
| Unity Version Control | 6.7% | 6.7% |
| Bitbucket | 10.2% | 6.2% |
| Apache Subversion (SVN) | 5.2% | 5.5% |
| Perforce P4 / Helix Core | 5.8% | 4.3% |
| Azure Repos / DevOps Services | 5.4% | 4.2% |
| Azure DevOps Server | 6.7% | 4.2% |
| Gitea | not asked | 3.8% |
| AWS CodeCommit | not asked | 2.9% |

### Git hosting still plays a major role

GitHub is the leading platform among game developers, too, at 68.2%, followed by GitLab at 23.0%. Another 20.4% run their own Git servers. Git hosting clearly has a substantial place in game development. The decision is which combination of hosting, large-file support, and asset tools will work for a particular project.

For a Git-based setup, test [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) with the project’s real assets. LFS stores the file contents separately from the references kept in Git, so storage and downloads both matter. Also check locking and engine integration, rather than assuming large-file support covers the entire workflow.

### Asset tools change the shortlist

Unity Version Control appears at 6.7%, alongside Bitbucket at 6.2% and Subversion at 5.5%. Perforce reaches 4.3%, and Gitea is used by 3.8%. The choices extend well beyond the platforms at the top of the general company list. Bitbucket’s decline shows up here as well: among game developers, it fell from 10.2% in 2025.

[Unity Version Control](https://docs.unity.com/en-us/unity-version-control) provides tools for code and content creators, including [file checkout and locking](https://docs.unity.com/en-us/unity-version-control/gluon/check-out-and-lock). Perforce offers exclusive locking and configurable workspaces. These are practical reasons to include them in an evaluation if your team spends much of its time working with large assets.

## What is happening among smaller Git platforms

In free-text answers, Gitea received more workplace mentions than Forgejo: 16 vs. 3. For personal projects, the order flipped: Codeberg had 40 mentions, Forgejo 29, and Gitea 21.

Developer Ecosystem 2026 · write-in answers

Codeberg and Forgejo lead for side projects, Gitea at work

Respondents who named the platform under “Other, please specify” (counts, not shares)

* At work
* Personal projects

Codeberg

0

40

Forgejo

3

29

Gitea

16

21

Gitee

4

6

Gerrit

4

0

SourceHut

0

3

Source: JetBrains Developer Ecosystem Survey 2026, unweighted counts of unique respondents mentioning each name in the repository-hosting question. At work n = 4,519; personal n = 3,280. Small samples: treat as directional, not as adoption rates.

Smaller Git platforms named in write-in answers, 2026, number of respondents

| Platform | At work | Personal projects |
| --- | --- | --- |
| Codeberg | 0 | 40 |
| Forgejo | 3 | 29 |
| Gitea | 16 | 21 |
| Gitee | 4 | 6 |
| Gerrit | 4 | 0 |
| SourceHut | 0 | 3 |

Forgejo is also closing the gap with Gitea. When we compare the same question wording year over year, Gitea led Forgejo 35 to 19 in personal-project mentions in 2025, and 54 to 48 in 2026. Among developers who reported using these platforms, Gitea stands out more in professional work, while Codeberg and Forgejo are more popular for personal projects.

### Figures for additional platforms

The table below adds the smaller platforms and rough estimates behind the rest of the comparison.

Developer Ecosystem 2026

### Smaller platforms: survey figures and write-in estimates

| Platform | Company use | Personal use |
| --- | --- | --- |
| AWS CodeCommit | 2.0% | 1.2% |
| JetBrains Space (discontinued) | 0.5% | 0.7% |
| SourceForge | 0.3% | 0.3% |
| Gitea | ~0.4% | ~0.6% |
| Forgejo | ~0.1% | ~0.9% |
| Codeberg | 0 mentions | ~1.2% |
| Gitee | ~0.1% | ~0.2% |
| Gogs | <0.1% | 0 mentions |
| SourceHut | 0 mentions | ~0.1% |

The ~ symbol marks a rough estimate from free-text answers. Details of the calculation and survey bases are in the source note below.

## What’s next: version control for code written with AI agents

The survey shows where teams keep their code today. A newer question is what version control should record when AI agents write part of that code. A commit shows what changed, but not the prompt, the agent’s reasoning, or the alternatives it rejected.

[Entire](https://entire.io/), a company founded by former GitHub CEO Thomas Dohmke, is one of the most visible attempts to close that gap. Its first product, Checkpoints, is an open-source CLI that saves an agent’s session context alongside each Git commit, on a separate branch so the main history stays clean.

> Agents reinvented how we produce code. It changed our tools and half of our workflow. It’s time for the other half to catch up.
> Today, we’re shipping Entire: the Git forge for agent-human collaboration. We’ve built @GoEntire using Entire. Now we want to see what you’ll build with it.
> Here’s why and what’s different. 🧵
>
> — Thomas Dohmke (@ashtom) [October 26, 2026](https://x.com/ashtom/status/2114763996691562540?ref_src=twsrc%5Etfw)

It works with coding agents such as Claude Code and Gemini CLI. Entire launched in February 2026, so it doesn’t appear in our survey data, but it is a sign of where Git workflows may go next: Git stays the foundation, with new layers built on top for teams that work alongside agents.

## Choose hosting and CI/CD platforms that match your workflow

You can choose your code hosting platform and CI/CD platform separately. For example, keep your code on GitHub and use TeamCity to build and test it.

TeamCity supports [Git, Perforce, and Subversion](https://www.jetbrains.com/help/teamcity/supported-platforms-and-environments.html). Its [Pull Requests feature](https://www.jetbrains.com/help/teamcity/pull-requests.html) works with GitHub, GitLab, Bitbucket, and Azure DevOps, while [Commit Status Publisher](https://www.jetbrains.com/help/teamcity/commit-status-publisher.html) sends build statuses back to your repository. Developers can see whether their checks passed without leaving the code review.

## So, which platform should you choose?

GitHub is a good starting point for projects with outside contributors. GitLab brings code hosting and CI/CD together. If your team already uses Jira or Azure DevOps, Bitbucket or Azure Repos may be a natural fit.

For self-hosted Git, consider Gitea or Forgejo. Codeberg offers hosting for free software projects. Game teams working with large assets should also look at Perforce and Unity Version Control.

Use the popularity figures to narrow your options. Then try them on a real project to see how they handle your code, reviews, and builds, and how much maintenance they require.

## Where the data comes from

Figures come from the *JetBrains Developer Ecosystem Report 2026*. Professional-use figures are based on 4,519 respondents; personal-use figures are based on the 3,280 respondents who work on personal projects.

AWS CodeCommit, Space, and SourceForge figures and the year-over-year comparison come from a second 2026 hosting question that kept the 2025 answer list. Multiple answers were allowed; game development used a separate question with different options (n = 1,473).

The main hosting figures are weighted survey results. Values marked with a ~ symbol are rough estimates: unweighted shares of respondents who named the platform in a write-in answer. They are not official adoption rates. The fact that a solution has zero mentions does not mean it has zero use.
