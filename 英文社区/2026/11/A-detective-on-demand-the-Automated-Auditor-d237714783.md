---
title: "A detective on demand: the Automated Auditor"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-24T18:33:40+08:00"
link: "https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor"
tags: ["自动化审计", "算力审计", "AI治理"]
---

# A detective on demand: the Automated Auditor

LessWrong文章提出用运行后即销毁的自动化审计器，在缺乏法律框架时验证前沿模型算力使用。

[阅读原文](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor)

## 内容

**TL;DR:** An automated auditor can make it possible to audit compute for frontier AI models. This is done by giving confidential information to an automated auditor in [a safe environment](https://arxiv.org/abs/2603.19011) that will be wiped after giving its report.[[1]](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fngxj7b5qkpv)  
  
It can be hard to send a credible signal. If a datacentre says "We are not running any training of frontier models", how do you know that they are telling the truth? Or if an employee that has signed an NDA says "According to what I see, this company is being reckless, but I can't reveal my reasons why I think this"?  
  
In cases such as these, there is insider information that can lead to conclusions that the insider wants to show publicly. The problem is that they do not want to leak any of the insider information.

If only we could have [a trusted auditor](https://arxiv.org/abs/2501.08970) look at this insider information and assess it. They could then share the outcome of their assessment without leaking any of the insider information. In a lot of cases there is a legal framework for these auditors.[[2]](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fn4prd0mc4hn9) In the case of [datacentre verification](https://aigi.ox.ac.uk/wp-content/uploads/2025/07/Verification_for_International_AI_Governance.pdf), this legal framework does not exist yet. This is because there is no [international agreement](https://arxiv.org/abs/2506.15867) to enforce legal audits.

This means there is a need for an automated auditor, which allows organizations to show the trustworthy result of an audit in places where it is not possible for a legal audit to take place. An automated auditor also has the advantage that it can be given more access because it is [wiped after a run](https://arxiv.org/abs/2502.07924).

The expected outsiders interested in this activity will be AI safety researchers and regulators. The general public can also benefit from the extra trust that can come from these reports.

This auditor needs to be trusted by both the insiders hosting it and the outsiders that want to understand where the report from the auditor comes from. So we want to satisfy both of their worries.

### Worries from the insider

In order to create a digital replacement for an auditor we need the insider to be able to trust that no unintended information will leak. This can be done by having the entire system be run on the insider's system with all outside communication being clear to the insider, as seen in the figure below. After the automated auditor is done, it will be wiped so it cannot leak any additional information.

### Worries from the outsider

The outsider's main concern is being able to trust the outcome. The outsider needs to know that the automated auditor has access to evidence that the insider is not able to fake. To do this we have to make sure that the auditor has access to sources of the hard-to-falsify evidence discussed below. Next, the insider might want to try tampering with the auditor itself. We deal with this by having the outsider make the package in which the automated auditor will run. If [this package is verified](https://deepmind.google/blog/piloting-the-worlds-first-double-blind-ai-evaluations/)[[3]](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fntt308m6cx5p) and automatically flags any misuse attempts, the insider can only run it in the intended way or risk triggering a public flag.

This automated auditor might look something like the design described below.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795462501/lexical_client_uploads/z6ze4oddf2nluz0atytw.png)

Figure 1: A visual explanation of the automated auditor's design.

This automated auditor at its core needs some kind of investigator whose only job it is to look for hard-to-falsify evidence. For this investigator we can lean on the consistency of scripts where possible, and the rest we will achieve with an LLM. We will talk about what hard-to-falsify evidence is below. This investigator is protected by a soft monitor that watches out for things like jailbreak attempts and manipulative text. All of this is then covered by a [hard cryptographic seal](https://arxiv.org/abs/2611.12604) that makes sure none of the data inside the AI model is altered and no unintended code is executed.

After finding the evidence it needs, this auditor will generate two reports. The first report will be an integrity report. Part of this is written by the hard seal and cannot be changed by the language model. Another part is written by the language model in which it states the parts of the investigation that limited it and the parts that went well. Alongside this integrity report there will be a finding which is an answer to the original question of what is being run on this datacentre.

These reports are given to the insider to check. The insider will either publicize these reports or it will be publicly known that they tried to run a report[[4]](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnz9xon61zpg) but decided not to reveal it. The insider cannot change the report; they can let it through or veto it. If they want to, they can choose to reveal the integrity report but not the finding. This can be done in cases where the finding leaked more information than the insider was comfortable with.

The automated auditor will work with its own working file within its safe environment. This file is destroyed along with the auditor after the reports are done.

### What is hard-to-falsify evidence?

Some evidence is harder to falsify than other evidence. It can be easy for an employee to lie about how much power the datacentre uses if there is no data. It is way harder to fake a power signal or a record from an external party. It can be easier to falsify employee statements or videos.

It can be easy to lie about how many GPUs a datacentre has if it does not have any documents. It is harder for the datacentre to lie about how many GPUs it bought from different companies if we can ask those companies to give their sales documents.

As you can see from these examples, hard-to-falsify evidence quickly leaves the domain of a single small program or script. To be able to interpret hard-to-falsify evidence, it can be necessary for the investigator to make hard judgement calls.

### A smart computer program

This automated auditor needs to be able to both run on a computer and understand the world that it is in. This year, large language models [have gotten the skills needed](https://metr.org/time-horizons/) to independently perform an entire audit of an organization, including asking original questions that the organization might not have prepared for and keeping track of what lines of evidence are trustworthy.

In order to help break this process down, we can have fixed checks for known evidence sources. These sources can be combined with judgement for the parts with less clear evidence, like employee statements.

### Simulating a datacentre for this auditor

I have started building a simulation for this auditor. This ideally simulation takes all of the hard-to-falsify checks that we know of and gives them to this automated auditor.[[5]](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fng9wzziqkmh5) My next post will go into detail about the simulated datacentre.

### What more could this be used for?

I think something like this could help employees blow the whistle on bad company behaviour. I believe there is still a lot of low-hanging fruit to pick by thinking of language models as "remote workers that stop existing when the job is done". If any of you have any other ideas that this technology can be used for, I would love to hear them.

1. **[^](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnrefgxj7b5qkpv)**

   #AI notice: This post is human-written. Opus 5.5 wrote up the visual, suggested copyedits and supported research by finding relevant sources.
2. **[^](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnref4prd0mc4hn9)**

   e.g. statutory financial auditors with confidentiality duties, or IAEA inspectors under safeguards agreements
3. **[^](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnreftt308m6cx5p)**

   The hardware signs a measurement of the code it's running (remote attestation), so the outsider can check it's their package.
4. **[^](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnrefz9xon61zpg)**

   Every run goes into a public log before it starts, as in the figure
5. **[^](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#fnrefg9wzziqkmh5)**

   Kimpson, Baker & Graham, "[Detecting AI Training in Datacentre Power](https://arxiv.org/abs/2610.30182)" and Sarbakysh & Moskvin, "[De-risking Interconnect Limits for AI Verification](https://techgov.intelligence.org/blog/de-risking-interconnect-limits-for-ai-verification)"

  
  
[Discuss](https://www.lesswrong.com/posts/pFtxnbiF2Ehohvd9e/a-detective-on-demand-the-automated-auditor#comments)
