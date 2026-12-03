---
title: "How Developers Use Cloud Providers in 2026: Five Years of JetBrains Data"
source: "The JetBrains Blog"
category: "技术工程"
score: 68
published: "2026-12-03T04:53:03+08:00"
link: "https://blog.jetbrains.com/research/2026/12/how-developers-use-cloud-providers-in-2026-five-years-of-jetbrains-data/"
tags: ["云厂商调研", "AWS 份额", "Hetzner"]
---

# How Developers Use Cloud Providers in 2026: Five Years of JetBrains Data

JetBrains 五年开发者调研显示 AWS 使用份额从 54% 降至 50%，欧洲 Hetzner 增长。

[阅读原文](https://blog.jetbrains.com/research/2026/12/how-developers-use-cloud-providers-in-2026-five-years-of-jetbrains-data/)

## 内容

*AWS remains the most widely reported provider, but its reach fell in the latest survey. In the EU, Hetzner gained ground. Five waves of the JetBrains State of Developer Ecosystem Survey, from 2022 to 2026, put those changes in context.*

A rented server, an object store, and a managed Kubernetes cluster can all appear under the same label: “the cloud”. A provider ranking leaves out much of that sort of granular detail. To fill in some of these gaps, we looked across five years of survey responses to see whose services developers report using, where the picture is changing, and what people do when they use more than one provider.

**Three takeaways**

* **AWS’s clearest decline is in the latest two waves.** Its share of cloud users changed little in 2022–2024, then fell from 54% to 50% in 2025–2026, without a clear gain for Azure or Google Cloud.
* **Hetzner drove the recent growth of the two European providers we track.** Hetzner and OVHcloud accounted for 21% of EU27 cloud users in 2026, up from 17% in 2025. About half of their users also reported AWS, Azure, or Google Cloud use.
* **Using two providers can mean using them for different jobs.** Among 197 respondents worldwide who described both AWS and Hetzner, applications were common on both; object storage was much more often an AWS task.

## AWS’s reach fell in the latest waves

Before we read into the data, we must first qualify one key point. Up until 2024, the provider question was only put to respondents who said they hosted applications “in a cloud service (AWS, MS Azure, GCP).” From 2025 onward, it was put to a random subsample of respondents without that filter. The share answering “None” rose from about 1% to over 20%. We count anyone who identified as a cloud user of any provider in any survey, but the earlier question reached a narrower population. Figure 1 therefore separates the two periods: We can compare years within each panel, but can’t interpret the gap between them as growth or decline.

![Line chart in two separate panels showing the share of cloud users worldwide who use AWS, Azure, and GCP. In 2022–2024, AWS is at 62%, 61%, and 59%; in 2025–2026, at 54% and 50%. Azure and GCP stay between 22% and 30% in both panels. The panels are not connected because the question was asked to different groups of respondents.](https://blog.jetbrains.com/wp-content/uploads/2026/12/v4_fig1_hyperscalers_history.png)

*Figure 1. Share of cloud users who ticked AWS, Azure, or Google Cloud (GCP), world, 2022–2026. Cloud users: 12,582, 12,826, and 2,449 in 2022–2024; 3,479 and 5,793 in 2025–2026. Weighted; bars show 95% confidence intervals. The panels come from different questionnaire designs, so the difference between 2024 and 2025 is not a measured change. Source: JetBrains State of Developer Ecosystem Survey.*

In the earlier period, AWS’s global share went from 62% to 59%, a difference the data can’t clearly distinguish from sampling variation. Its US share stayed between 67% and 70%, and its share in the rest of the world (outside the US, EU27, and mainland China) hovered around 70%. Azure edged up from 25% to 28% globally, while Google Cloud (GCP) stayed at 22%–24%.

The latest two waves show a clearer change. Between 2025 and 2026, AWS fell from 54% to 50% of cloud users worldwide, from 69% to 60% in the US, and from 51% to 44% in the EU’s 27 member states (EU27). The rest of the world also recorded a decline.

Azure and Google Cloud show no clear global gain over the same period. Azure stayed at 27%, and Google Cloud’s move from 28% to 30% is within the margin of error. In the EU27, Azure fell too, from 39% to 33%. Combining the two historical panels would make Google Cloud look like a steady gainer since 2022. Within each panel, however, its share changes little. The apparent longer-term increase coincides with the change in the questionnaire logic.

Each wave surveys different people, so these results describe a change in reported use. They don’t identify developers who left AWS, tell us their primary provider, or measure spending. The survey supports a recent decline in AWS’s reach, but cannot date its beginning from the gap between 2024 and 2025.

### What might explain the decline?

**The platform layer hides AWS.** More developers now deploy through platforms like Vercel, Netlify, Render, Railway, or Supabase, many of which run on AWS. They don’t think of themselves as AWS users and so either tick the specific platform or “None” instead. AWS’s share of direct users falls even if its share of workloads doesn’t. This fits Azure and Google Cloud not gaining: Nobody won AWS’s share, it moved up a layer.

**Cost pressure trims secondary AWS accounts.** Cost visibility is the most frequently cited challenge (46%). Teams that kept a small AWS footprint “just in case” (a bucket, a Lambda, or a test account) may consolidate onto their main provider. That lowers any-use reach without moving many workloads. AWS’s position as the default second provider would make it the first to lose these marginal users. However, we see no evidence in the data to support this hypothesis: In the US, the decline is mainly among those who used AWS as their sole provider.

**Sovereignty concerns in the EU (and possibly beyond, as discussed below)**. The EU decline (51% to 44%) is larger than the global one. From 2025, public debate about dependence on US providers grew in Europe: the CLOUD Act, trade tensions, “EuroStack”-type initiatives, and public-sector procurement rules. Developers in regulated or public-sector work may face new pressure to avoid US hyperscalers for new projects. This doesn’t explain the US drop (69% to 60%), so at best it is one of several causes.

After all the hypotheses and tests, as far as we can see, the AWS decline is broad. It shows up in every region except China, at almost every company size, in every role, sector, and AI group. It isn’t explained by the shifts in sample mix we can measure. So the reason is a real change in reported use.

Spending tells a different story from reach. Amazon’s own results show AWS revenue growing faster in 2026 than in 2025: [39% year on year in the third quarter of 2026](https://www.sec.gov/Archives/edgar/data/0001018724/000101872426000038/amzn-20260930xex991.htm), against 20% a year earlier. The decline we measure is in the number of developers who report using AWS, not in how much is spent on it. Even so, AWS is growing more slowly than the market as a whole. Synergy Research Group puts its share of cloud infrastructure spending at [28% in the second quarter of 2026](https://www.srgresearch.com/articles/q2-cloud-market-passes-143-billion-highest-growth-rate-in-eight-years), down from [a little over 32% in 2021](https://www.srgresearch.com/articles/cloud-market-share-trends-big-three-together-hold-63-while-oracle-and-the-neoclouds-inch-higher), as Microsoft and Google grow faster.

## Geography changes the ranking

A global ranking can make a provider look universal when much of its use is concentrated in one region. The 2026 results show how much depends on where respondents live.

![Heatmap of cloud provider use by region in 2026. At least one of AWS, Azure, and GCP is used by 76% of cloud users worldwide, 90% in the US, 87% in the rest of the world, 78% in the EU27, and 35% in China, where Alibaba Cloud leads at 72% and Tencent Cloud reaches 30%. Hetzner reaches 17% in the EU27 and no more than 5% in other regions.](https://blog.jetbrains.com/wp-content/uploads/2026/12/v4_fig2_regions_2026-1.png)

*Figure 2. Share of cloud users in each region who ticked the provider, 2026. Region is the respondent’s country of residence. Source: JetBrains State of Developer Ecosystem Survey 2026.*

At least one of AWS, Azure, and Google Cloud is used by 90% of cloud users in the US, 78% in the EU27, and 35% in mainland China. We call these three providers the hyperscalers throughout this article. In China, Alibaba Cloud (72%) and Tencent Cloud (30%) are well ahead of AWS (22%). Alibaba’s global share of 17% largely reflects its use in China.

The EU27 has a different pattern again. AWS still leads, but Hetzner, at 17%, sits immediately behind the three hyperscalers. Country differences matter here: 31% of cloud users in Germany report Hetzner, while 24% in France report OVHcloud. In Spain, 9% report either provider. Even within the EU, a single average hides quite different provider mixes.

## Hetzner leads the recent growth in the EU

The European story also shifts over the two periods. Under the earlier questionnaire, the combined share of EU27 cloud users reporting Hetzner or OVHcloud was 11% in 2022, 10% in 2023, and 9% in 2024. Hetzner stayed near 7%; OVHcloud fell from 5% to 3% in 2023, for reasons the survey doesn’t reveal.

![Line chart in two separate panels for EU27 cloud users. The share using Hetzner or OVHcloud is 11%, 10%, and 9% in 2022–2024, and 17% and 21% in 2025–2026. Hetzner alone rises from 12% to 17% between 2025 and 2026; OVHcloud stays between 3% and 7% throughout.](https://blog.jetbrains.com/wp-content/uploads/2026/12/v4_fig3_eu_history-1.png)

*Figure 3. Share of EU27 cloud users who ticked Hetzner or OVHcloud, and each provider separately, 2022–2026. EU27 cloud users: 3,504, 4,043, and 790 in 2022–2024; 1,218 and 1,740 in 2025–2026. Weighted; bars show 95% confidence intervals. The difference between 2024 and 2025 is not a measured change. Source: JetBrains State of Developer Ecosystem Survey.*

The 2025 jump to 17% is where the old filter matters most. Through 2024, the provider question went only to respondents who selected the hosting option “In a cloud service (AWS, MS Azure, GCP)”. Someone running applications on rented Hetzner servers might not have identified with an option that named only the three hyperscalers. The overlap between providers supports this interpretation: before 2025, 67%–71% of EU27 Hetzner or OVHcloud users also reported a hyperscaler, compared to 47%–51% afterward. Removing the filter likely brought in users who were previously missed, and we can’t separate that effect from real growth across the break.

Within the new design, the increase is clearer. The combined share rose from 17% to 21% of EU27 cloud users between 2025 and 2026, with a 95% confidence interval for the change of +1.2 to +8.2 percentage points. Hetzner accounts for almost all of it, rising from 12% to 17%; OVHcloud’s move from 6% to 7% is within the margin of error. The increase holds after adjustments for country, employment status, company size, and the survey’s routing.

Growth wasn’t uniform across countries, and the smaller country samples call for caution. Company size gives a clearer picture of where these providers are used today: more than a third of EU27 cloud users at firms with 2–10 people report Hetzner or OVHcloud, compared with 8%–9% at companies with more than 1,000 employees.

We initially expected European providers to be mostly an addition to a hyperscaler. The results only partly support that idea. In 2026, 47% of EU27 Hetzner or OVHcloud users also reported AWS, Azure, or Google Cloud (95% confidence interval 41%–53%; 407 respondents). The remaining users reported none of the three, though they could use other providers.

Recent growth was more evident in that second group. Between 2025 and 2026, the share of EU27 cloud users reporting Hetzner or OVHcloud without a hyperscaler rose from 8% to 11%. Among hyperscaler users, the share also reporting either European provider went from 10.5% to 12.9%, a change the data can’t clearly distinguish from zero. The European story includes both combinations and setups without the big three; it doesn’t establish a flow of customers from one to the other.

## Applications on both, object storage mainly on AWS

Provider names alone leave another question open: What does each service do? To compare AWS and Hetzner without comparing two different groups of users, we looked at the 197 respondents worldwide who described their use of both. Of these, 94 lived in the EU27.

![Grouped bar chart comparing what the same 197 respondents use AWS and Hetzner for in 2026. Running apps and services: 74% for AWS and 78% for Hetzner. Object storage: 75% versus 24%. Container registry: 41% versus 12%. Network and load balancing: 49% versus 32%. CI/CD: 29% versus 27%.](https://blog.jetbrains.com/wp-content/uploads/2026/12/v6_fig4_aws_hetzner_bars.png)

*Figure 4. Purposes named for AWS and for Hetzner by respondents who answered both rows, world, 2026 (n = 197; effective sample size 84). Multiple answers; paired differences with 95% confidence intervals are given in the chart note. Source:*  *2026.*

Running applications is common on both: 74% named it for AWS and 78% for Hetzner, without a clear difference. Object storage separates the profiles much more sharply: 75% named AWS and 24% Hetzner. Container registries were also named more often for AWS.

This fits a setup in which applications run across providers while a hyperscaler supplies more of the managed services. It remains an interpretation: A respondent may be describing several unrelated projects. The sample is modest, and the answers record current use rather than the history of those workloads.

Cloud hosting also leaves room for substantial operational work. Among cloud users who answered the CI/CD question, 46% run their primary CI/CD tool on cloud instances they or their company manage, while 26% use a fully managed service. JetBrains’ [guide to cloud-hosted CI](https://www.jetbrains.com/teamcity/ci-cd-guide/cloud-ci/#cloud-ci-explained) explains the practical distinction: Renting the infrastructure and handing over the operation of the CI service are separate decisions.

For teams that want more control over their CI/CD infrastructure, [TeamCity](https://www.jetbrains.com/teamcity/) offers flexible deployment options. You can run build agents on your own hardware or cloud infrastructure, including AWS, Hetzner, and other providers, and choose where your builds run based on your performance and cost requirements.

## Working with cloud infrastructure from the IDE

At JetBrains, we work on making these everyday infrastructure tasks easier to handle from the IDE. For a small team developing on a rented server, [remote development over SSH](https://www.jetbrains.com/help/idea/remote-development-overview.html), through the IDE or JetBrains Gateway, lets the IDE backend run on that server, including a suitable Hetzner machine. IntelliJ IDEA with an Ultimate subscription also brings Docker, Compose, and Dev Containers into the workflow, including connections to remote Docker hosts over SSH. Its Terraform and HCL plugin supports plan/apply workflows for Terraform and OpenTofu, useful with Hetzner Cloud’s own provider. For cluster-based applications, [Kubernetes tools](https://www.jetbrains.com/help/idea/kubernetes.html) put resource browsing, pod logs, YAML deployment, and debugging within reach of the code. These integrations address the work around a provider choice: connecting to the environment, changing its configuration, and investigating what went wrong.

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/image.png)

*Remote development over SSH in IntelliJ IDEA. Source:* [*JetBrains documentation*](https://www.jetbrains.com/help/idea/2026.3/remote-development-starting-page.html#start_from_IDE)*.*

## What has changed, and what still takes work

The five waves give us two distinct chapters. In 2022–2024, AWS’s reach was broadly stable and the two European providers showed no growth in the EU27. In 2025–2026, AWS’s share fell without a clear global gain for Azure or Google Cloud, while Hetzner gained in the EU. The questionnaire change prevents us from joining those chapters into a continuous trend.

The current provider mix is more varied than an account of European services supplementing hyperscalers would suggest. About half of EU27 Hetzner or OVHcloud users report none of the big three. Among respondents who do combine AWS and Hetzner, the two providers have visibly different roles in object storage, even though applications run on both.

Those choices still leave familiar work to do. Cost visibility is the challenge cloud users name most often (46%), closely followed by debugging (44%). Among EU27 respondents combining a hyperscaler with Hetzner or OVHcloud, 29% name lock-in or portability, about twice the share in the other groups. A wider provider mix can coexist with difficult dependencies. Understanding the cloud developers use means looking at the services they rely on and the work they manage themselves, as well as the names on the bill.
