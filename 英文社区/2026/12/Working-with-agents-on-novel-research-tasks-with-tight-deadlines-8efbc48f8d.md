---
title: "Working with agents on novel research tasks with tight deadlines"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-02T12:00:58+08:00"
link: "https://www.lesswrong.com/posts/eYDkbCKEwcwZvN8D6/working-with-agents-on-novel-research-tasks-with-tight"
tags: ["Agent协作", "wall-clock时间", "中间结果落盘"]
---

# Working with agents on novel research tasks with tight deadlines

作者总结在紧期限研究任务中与AI agent协作的经验，提出明确时限、缓存中间结果与并行执行等建议。

[阅读原文](https://www.lesswrong.com/posts/eYDkbCKEwcwZvN8D6/working-with-agents-on-novel-research-tasks-with-tight)

## 内容

My Inkhaven post for today was going to be an analysis of certain elements of song structure in popular music. However, I dramatically overestimated the quality of state-of-the-art tooling for programmatically performing that analysis. I also ran into a problem that occurs moderately frequently in my day-to-day job: agents have no sense of wall-clock time and will waste quite a lot of it doing horribly inefficient things if you aren't paying attention. This problem is much worse when you're on a one-day deadline. If I ever dare try to conduct a novel research project on such a tight deadline in the future, there are a few things that I might try to improve the situation.

1. Try much harder to quickly find a research direction or angle that I'm interested in. Spending hours dithering because none of my ideas seem exciting isn't productive. If I don't feel excited when I think about a post title, just give up immediately.
2. Attempt to establish early on in conversations with models that optimizing for wall-clock time is important. Absent more specific guidance, this will probably fail, but it's worth a shot.
   1. Be concrete about quantities and durations.
3. Provide standing instructions that anything the model does should save intermediate outputs or representations to disk so that future runs don't need to refetch or regenerate them. Models love not saving outputs to disk and instead rerunning the script to refetch or regenerate them.
4. Provide standing instructions to avoid setting extremely long timeouts on commands. Models love setting 300-second timeouts and then waiting 5 minutes for a command to fail when it should have only taken at most a few seconds to succeed.
5. Provide standing instructions to make sure everything is running in parallel. Models love writing code that runs sequentially and adding extended waits after each item.
6. Provide standing instructions to always test on a very small subset of items before running larger batch operations. Models love rerunning the entire pipeline on all of your inputs.
7. Derisk your process and assumptions by manually inspecting the final outputs for a single item before doing any sort of optimization or iteration on the entire pipeline.
8. Pay for remote compute (CPUs or GPUs) if this would provide any meaningful speedup. Time is expensive.
9. Abandon ship early if it turns out that there are no good existing solutions for the kinds of analysis you need to perform. Otherwise, give an agent a high-level goal and let it run in the background, then go do something else. Definitely don't spend an hour doing R&D to improve on the state of the art for digital signal processing for drum track analysis, even if it seems tractable.
10. Just try having a model read raw output/signal directly rather than attempting to use an off-the-shelf or custom classifier. If there are any examples with the ground truth available to calibrate against, this can work unreasonably well, especially if you only need to get the information once.
11. Don't have RSI. If you have RSI and need to talk to your computer, go to a room without other people in it.

  
  
[Discuss](https://www.lesswrong.com/posts/eYDkbCKEwcwZvN8D6/working-with-agents-on-novel-research-tasks-with-tight#comments)
