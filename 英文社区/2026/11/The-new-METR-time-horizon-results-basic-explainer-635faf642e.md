---
title: "The new METR time horizon results: basic explainer"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-24T17:34:59+08:00"
link: "https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer"
tags: ["METR", "时间跨度", "AI能力评估"]
---

# The new METR time horizon results: basic explainer

作者用简化图表解读METR最新时间跨度结果，指模型在可验证任务上快速超过熟练人类，能力测量本身变难。

[阅读原文](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer)

## 内容

You may have seen that METR released [new time horizons results](https://metr.org/blog/2026-11-20-q4-2026-capability-update/). If you’re like me, you may have thought “hmm, this seems important”, followed by some amount of “I’m not sure what I’m looking at”. Despite working on similar things and generally being the-kind-of-person-who-should-understand-this, I was having a hard time interpreting the plots and parsing all the takeaways.

But it does seem important! So I’ve given myself three hours to go through the post, and present my understanding of the main takeaways, using simplified plots. I emphasize that this is intended as a companion piece to the full METR post, and I defer to the original for details, methodology, and limitations.

I’m writing this with a [more general audience in mind](https://www.lesswrong.com/posts/yLdgq9uAxDHzqXdjj/more-people-should-write-basic-ai-safety-explainers): ideally, you should be able to send the below text to your friends and family. If I've made a mistake in representing the results, please let me know and I'm happy to amend.

---

# Summary

The third-party AI nonprofit [METR](https://metr.org/) is trying to understand whether AIs are about to dramatically accelerate AI research, as this could be [catastrophic](https://ai-2027.com/). After studying the kinds of tasks AIs can do fully autonomously, **METR can’t rule out whether AI capabilities will improve so quickly that humans won’t be able to understand or react to catastrophic risks posed by AIs**.

Specifically, compared to their results from 2025, they’ve found that:

1. Models are quickly becoming better than almost all skilled humans at verifiable work (like writing code).
2. Models are actually becoming so good that it’s hard to even measure their capabilities.

The primary metric here is “how long would it take a person to do the same task”.  The below plot shows the pace of AI progress compared to the one estimated in March 2025 using similar methods.[[1]](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer#fnlueth6hjwq) METR finds that **current publicly released AI models can do tasks** ***fully autonomously*** **that would take a human researcher ~40 hours to do**. It is important to note that Anthropic and OpenAI have internal models which are [better than the public models](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/).

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511742/lexical_client_uploads/wfshs9utmqcbximntqwz.png)

# Further details

The researchers use two types of tasks to measure AI progress:

1. **TH1.1**: their previous suite of tasks
2. **TH2**: their new set of tasks. These can be split in several ways:
   1. Some TH2 tasks, like writing code, are “easy to verify” in that their solutions can be easily checked for correctness. Others, like critiquing philosophical arguments, are “hard to verify”. Most of the tasks in this new dataset are easy to verify.
   2. Some tasks are “cheap to collect” and others are “expensive to collect”. This is relevant because the ones that are both easy-to-collect and easy-to-verify are roughly the ones that are “easy” to train AIs on!

Their new tasks are harder than their old tasks. For instance, it takes people longer to do the new tasks than the old ones:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511914/lexical_client_uploads/fksjwc1c37crmznjevlm.png)

## Results

**1. Despite the new verifiable tasks being more difficult, the models seem to be improving on them** ***faster*** **than they were on the old ones.** Each point in the below plot shows a single AI model. We plot its value by seeing what length of task the model can do correctly 50% of the time.

Importantly, on the new harder tasks, models are doubling the length-of-task they can do **every 1.7 months**. There is a reasonable amount of uncertainty on this estimate though. Here are the scores on the new verifiable tasks vs. the old ones:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511794/lexical_client_uploads/zug1mivedmj6b2hl4c3l.png)

**2. On tasks with many human reference points, the best models are already outperforming nearly all humans**. The below plot shows comparisons of AIs against top human contestants on [coding contests](https://azspcs.com/). METR estimates that “a dedicated human participant might spend between 90 and 180 hours” on these.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511805/lexical_client_uploads/dwuvbdqlqtdxqrlbuyn8.png)

**3. Models are not yet able to effectively measure their own capabilities.** METR measured whether the AIs are able to make tasks which METR would be willing to include in this research. They find that models are improving at this, but not yet able to make tasks which METR would use. This is important because **if AI models are able to measure their own capabilities, then this could suggest they can train themselves without human input**.[[2]](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer#fn5j6yhflkvtv) METR also notes that models are not well-calibrated at judging whether tasks are above the bar.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511816/lexical_client_uploads/qftxuwloknp370jl3mzf.png)

**4. AIs are improving at relatively “cheap-to-collect” and “difficult-to-collect” tasks at roughly the same rate**. Tasks might be difficult to collect for many reasons, such as requiring a large amount of compute to produce or involving interactions with the real-world. METR finds that, when tasks are difficult to collect relative to how long they take to complete, the models perform worse. However, the models are improving on these relatively cheap and costly tasks at roughly equal rates:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795511830/lexical_client_uploads/ud03dlkbrpeel8ymtn0o.png)

1. **[^](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer#fnreflueth6hjwq)**

   Methodology for all the plots can be found [here](https://docs.google.com/document/d/1t_lEqFwZLwYDKw4qdlO0DB2SVFZHSJ6eaZD2yHf5ah8/edit?usp=sharing).
2. **[^](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer#fnref5j6yhflkvtv)**

   This is my personal read of the results. To my knowledge, METR does not make this implication.

  
  
[Discuss](https://www.lesswrong.com/posts/nCjAug5FgsCevAEGg/the-new-metr-time-horizon-results-basic-explainer#comments)
