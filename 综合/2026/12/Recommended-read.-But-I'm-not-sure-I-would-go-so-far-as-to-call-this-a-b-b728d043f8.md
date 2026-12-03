---
title: "Recommended read. But I'm not sure I would go so far as to call this a \"bitter lesson for agent memo..."
source: "elvis(@omarsar0)"
category: "综合"
score: 68
published: "2026-12-04T02:59:54+08:00"
link: "https://x.com/omarsar0/status/2128564903094940014"
tags: ["Agent 记忆", "检索架构", "记忆评测"]
---

# Recommended read. But I'm not sure I would go so far as to call this a "bitter lesson for agent memo...

elvis 讨论 Agent 记忆的“苦涩教训”，认为原始日志直搜与压缩层各有适用域，需按场景自建评测。

[阅读原文](https://x.com/omarsar0/status/2128564903094940014)

## 内容

Recommended read. But I'm not sure I would go so far as to call this a "bitter lesson for agent memory".   
  
There is no denying that improvements in model capabilities have unlocked incredible performance in agentic search, which is why direct search over uncompressed logs works in the scoped experiment.   
  
I think this is useful in some scenarios and not applicable across industrial retrieval problems.   
  
For instance, I use this type of search and memory system for agent-to-agent communication. I have found it extremely useful to let my agent search the message logs of other related agent sessions (all backed by SQL).  
  
For other use cases—research, wikis, graphs, and structured data—compressed layers work better.   
  
When it comes to memory, the effectiveness of the system you use depends on the application and domain. There really hasn't been a generalized system that just works for all use cases. I think different types of memory systems, like domain-specific harnesses, will need to exist.   
  
Also, today's memory benchmark results aren't something I would use to determine whether one memory system is better than another. Results on FrontierMemory (instead of just testing recall, test memory quality and how it transfers to new tasks) might be interesting to see (not sure if they exist already). Public benchmarks are a useful signal, but to test the real feasibility of a memory system, you need to run your own evals with your own data.   
  
I also think latency is where many of these specialized memory systems shine, and you want that in many consumer-facing applications.   
  
As with everything in retrieval (I've been doing this since my PhD way over a decade ago), I have learned that hybrid systems are typically the best. The essay actually proposes something along these lines (a cache and an index layered over the raw log).

![june](https://pbs.twimg.com/profile_images/2041803900513349637/BlfDkixk_normal.jpg)

june@arjunkmrm

I wrote about the bitter lesson for agent memory.  
  
We show that an agent running SQL queries on its own event logs achieves SOTA on all major memory benchmarks, and scales with model intelligence.  
  
We also found that dreaming doesn't add meaningful gains over raw logs as models get more capable.  
  
Current memory systems lose valuable task-relevant information during compression. In contrast, agentic search over an event log defers compression until query time. As model capability increases, they get better at finding relevant information directly from the uncompressed logs. An engineered memory store eventually becomes a bottleneck.  
  
Inspired by information theory (and epistemic foraging), this essay proposes that the goal of memory systems is to increase the epistemic value of search over an event log. It also suggests a design for a memory system that's built as a hierarchy of derived views over an immutable event log.   
  
Read more here:  
[hatchery.build/blog/the-bitte…](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

[🔗 View Quoted Tweet](https://x.com/arjunkmrm/status/2128150195246661867)

💬32🔄11❤️21👀2265📊29
