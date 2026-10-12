---
title: "FrontierCode 1.1 is now on @ArtificialAnlys!\n\nBuilt with open-source maintainers, FrontierCode is th..."
source: "Cognition(@cognition_labs)"
category: "人工智能"
score: 85
published: "2026-10-13T03:32:59+08:00"
link: "https://x.com/cognition/status/2109729058745725037"
tags: ["FrontierCode", "代码可合并性", "Cognition"]
---

# FrontierCode 1.1 is now on @ArtificialAnlys!

Built with open-source maintainers, FrontierCode is th...

Cognition官方宣布FrontierCode 1.1上线Artificial Analysis，评测代码端到端质量与可合并性。

[阅读原文](https://x.com/cognition/status/2109729058745725037)

## 内容

FrontierCode 1.1 is now on [@ArtificialAnlys](https://x.com/ArtificialAnlys)!  
  
Built with open-source maintainers, FrontierCode is the first benchmark to measure end-to-end code quality and mergeability: would the maintainer actually merge this PR?

![Artificial Analysis](https://pbs.twimg.com/profile_images/2042402069320290304/A8C1lP07_normal.jpg)

Artificial Analysis@ArtificialAnlys

We're launching our leaderboard for FrontierCode 1.1, a private evaluation from Cognition that tests models on completing coding tasks in a way that would actually get merged by maintainers of real-world repositories  
  
[@cognition](https://x.com/cognition) announced FrontierCode in June 2026 and updated it to version 1.1 in July. Cognition built the dataset with open source maintainers who spent more than 40 hours per task. Each task requires the agent to make a change to a real open source repository, then checks both unit tests and qualitative tests for what maintainers would require to merge the change.  
  
We run FrontierCode 1.1 Main, the primary 100-task set of the benchmark's 150 tasks, using our Stirrup open source reference harness for apples-to-apples comparisons across models. All tasks are private to avoid contamination. Each attempt is graded with both blocking and non-blocking criteria. An attempt that fails any blocking check scores zero, and one that passes them all scores between 70% and 100%.  
  
Unlike other coding evaluations, FrontierCode has a more holistic view of success based on real usage. Models need to pass unit tests, but are also assessed on behaviors like making excessive changes and large diffs, modifying files outside the relevant scope, or adding unhelpful tests. We think this approach is valuable in the current context: models are now very capable at coding tasks, but their changes can still require substantial cleanup before a maintainer would merge them.  
  
Key takeaways:  
  
➤ Leading models still fail more than 40% of the time: Claude Opus 5.5 (max with fallback) leads at a score of 52% after passing blockers in 58% of its attempts. Nine of the 100 tasks were not passed in any attempt by any of the models we evaluated for launch  
  
➤ The top of the leaderboard is tightly packed: nine models from six labs score between 43% and 52%. MiMo-V2.6-Pro is the leading open weights model at 45%, followed by DeepSeek V4.1 Flash (max) and Kimi K3 (max) at 44%  
  
➤ GPT-6.1 Sol (max) offers the strongest performance for its cost: At $0.81 per task it scores 49%, matching Claude Fable 5.1 (max with fallback). This means it achieves similar performance to leading Anthropic models, at less than a tenth of the cost per task  
  
Thank you to [@silasalberti](https://x.com/silasalberti), [@ybenpan](https://x.com/ybenpan), [@cl571128](https://x.com/cl571128), and the rest of the team at Cognition for building FrontierCode and collaborating with us to bring it to Artificial Analysis - we’re working to add FrontierCode to our coding agent leaderboard very soon.

![Tweet Image](https://pbs.twimg.com/media/HUcm3unakAAZP4t.jpg)

[🔗 View Quoted Tweet](https://x.com/ArtificialAnlys/status/2109703511843979391)

💬5🔄3❤️39👀2502📊7
