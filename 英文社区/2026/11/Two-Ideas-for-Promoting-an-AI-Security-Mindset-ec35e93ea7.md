---
title: "Two Ideas for Promoting an AI Security Mindset"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-11-24T00:46:34+08:00"
link: "https://www.lesswrong.com/posts/apofKE9eCMBzD2bHE/two-ideas-for-promoting-an-ai-security-mindset"
tags: ["AI安全", "漏洞赏金", "责任立法"]
---

# Two Ideas for Promoting an AI Security Mindset

LessWrong 文章提出两项建议以推动 AI 公司建立安全思维：设立入侵 AI 公司的漏洞赏金计划，以及调整用户滥用场景下的责任法律。

[阅读原文](https://www.lesswrong.com/posts/apofKE9eCMBzD2bHE/two-ideas-for-promoting-an-ai-security-mindset)

## 内容

Here are ideas that are designed to both jolt the AI companies into adopting a security mindset that’s appropriate for handling human-level AIs, and to modestly slow the race to superintelligence. These are not intended as full solutions to either goal.

It is becoming urgent for AI companies to improve the security of their computers, in order to reduce the risk that some arbitrary outsider can take control of the goals of a powerful AI.

### 1.

I want a bug bounty program loosely patterned after the Hack the Pentagon bug bounty program, with break-ins adjudicated by a government agency.

I propose that bounties be paid to people who can break into an AI company. Have the program plant a canary: a file in the training pipeline that only something with write access to critical systems could modify. Participating hackers get rewards for altering the canary.

The canary reduces the subjectivity of the adjudication, but the agency will still want to make some subjective judgments about the bug severity. I’m thinking of bounties in the $100K to $5M range depending on how hard it looks for the exploit to be used to alter AI weights undetected.

In order to ensure that the AI company faces strong incentives, it should be fined roughly 10 times the rewards that get paid to the hackers.

I want this program to continue indefinitely.

There’s some risk that the program will enable some theft of weights that wouldn’t otherwise be possible. I’m not too concerned about theft of today’s models, but I expect I will become a good deal more concerned about theft of weights in 6 to 12 months.

I suggest that this initially apply to Anthropic and OpenAI, and within a few months be extended to something like 6 or 8 other companies.

### 2.

My second proposal involves modest changes to liability laws, focused on what happens when a user gives an AI a prompt that causes the AI to do something illegal, or something that would be illegal if a human did it intentionally.

I’m mostly imagining cases where a user asks for something that the AI is unable to accomplish in a legal manner, and for which illegal acts might help the AI accomplish the goal. This should cause significant user pressure on AI companies to reliably report what users should do in order to safely use the AI.

We already have a limited example that outlines the kind of result that I’m hoping for. Microsoft has a [Customer Copyright Commitment](https://blogs.microsoft.com/on-the-issues/2023/09/07/copilot-copyright-commitment-ai-legal-concerns/) that says when Microsoft will take responsibility for copyright infringement from using AI, and when it will leave that responsibility to a commercial customer. I’m trying to create an incentive to extend that to all users, and to a much wider set of possible harms.

I want the law to make it clear that at least one of the user or the AI company will be liable for damages, and maybe both. There should be a presumption that users are responsible for determining whether they’re using the AI safely.

Maybe this will be classified as a no-fault loss-allocation rule in cases where all parties claim to have acted reasonably, but I want to at least move in the direction of presuming that many existing AI practices are not as reasonable as people are treating them.

I intend this to create strong pressure for users to switch to AIs whose creators are best able to promise that the AI will behave safely.

This will be especially difficult for agentic tasks where it’s hard to see the connection between the user prompt and the agent’s actions. That’s intentional. Those conditions are where I expect the biggest dangers to come from in the near future. If my proposal ends up functioning as a selective pause on the riskiest capability advances, that seems mostly good.

Open weights are a bit more complex. The creator still needs some liability for the weights that they release. I’m guessing there should also be liability for a person who modifies weights in a way that increases risk. I want to implement the law in a way that preserves the [benefits of open weights](https://x.com/ramez/status/2124041831524806905), but I’m unsure how well those goals can be reconciled. The issue might be moot, because safety concerns are somewhat likely to cause governments to limit the availability of the most powerful open weight models.

I presume this should only apply to AIs above some capability threshold, set somewhere near the level of the current best models. An actual law would need something more precise here – maybe a regulator who certifies models as being below the threshold?

I’m unsure what to do with the case where the user is working for the company that created the AI. The law could hold the individual user personally liable in addition to probable liability for the company. But I’m guessing that even without that provision, the law will provide enough incentive in the near term to accomplish my objectives.

I have some concerns that this law will become less effective when AI companies become reluctant to release their best models to the public. But I’m mainly suggesting this as a near-term stopgap until we can get something better.

Both proposals require some potentially controversial legislation, which could delay implementation more than I’m comfortable with. So the proposals likely depend on the government treating AI risk as unusually urgent.

  
  
[Discuss](https://www.lesswrong.com/posts/apofKE9eCMBzD2bHE/two-ideas-for-promoting-an-ai-security-mindset#comments)
