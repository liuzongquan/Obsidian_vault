---
title: "Long-horizon agents and durable execution"
source: "Martin Fowler"
category: "综合"
score: 78
published: "2026-11-10T22:10:00+08:00"
link: "https://martinfowler.com/articles/durable-execution-agents.html"
tags: ["长时程Agent", "持久化执行", "故障恢复"]
---

# Long-horizon agents and durable execution

文章介绍持久化执行模式，让长时程 Agent 在崩溃或网络故障后恢复并重建状态。

[阅读原文](https://martinfowler.com/articles/durable-execution-agents.html)

## 内容

[![](https://martinfowler.com/articles/durable-execution-agents/card.png)](https://martinfowler.com/articles/durable-execution-agents.html)

Long-horizon agents can automate complex tasks that take days or weeks
to complete and involve multiple exchanges with people and external
systems. Many things can go wrong during this time, including process
crashes, network failures, and unanticipated real-world behavior.
**Kiran Prakash** explains durable execution: an emerging
pattern that helps agents recover from these failures and move towards
their goal. In this programming model, the runtime keeps a record of the
result of each step that interacts with the outside world so that, when a
failure occurs, the program runs again, completed steps are skipped, and
the program's state is rebuilt from the record.

[more…](https://martinfowler.com/articles/durable-execution-agents.html)
