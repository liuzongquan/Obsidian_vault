---
title: "Airbnb 开源内部使用的工作流引擎 Skipper：把可恢复的工作流嵌进服务，不必另建编排集群；面向 Java、Kotlin 服务，解决多步业务中常见的问题：执行到一半进程崩溃、下游暂时失败，流程..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 68
published: "2026-11-11T10:03:47+08:00"
link: "https://x.com/shao__meng/status/2120336655093735868"
tags: ["Airbnb Skipper", "工作流引擎", "开源"]
---

# Airbnb 开源内部使用的工作流引擎 Skipper：把可恢复的工作流嵌进服务，不必另建编排集群；面向 Java、Kotlin 服务，解决多步业务中常见的问题：执行到一半进程崩溃、下游暂时失败，流程...

Airbnb 开源嵌入式工作流引擎 Skipper，面向 Java/Kotlin 服务实现持久化与故障恢复，Apache 2.0 许可。

[阅读原文](https://x.com/shao__meng/status/2120336655093735868)

## 内容

Airbnb 开源内部使用的工作流引擎 Skipper：把可恢复的工作流嵌进服务，不必另建编排集群；面向 Java、Kotlin 服务，解决多步业务中常见的问题：执行到一半进程崩溃、下游暂时失败，流程怎样继续，而不是从头盲目重做。  
  
开源地址：[github.com/airbnb/skipper](https://github.com/airbnb/skipper)  
  
核心机制：执行在服务里，进度存进数据库  
  
Skipper 作为库嵌入现有服务，运行时和调度器随服务一起部署，不需要独立的工作流编排集群。多个服务副本共享数据库，用租约协调任务；某个副本失败后，其他副本可以接管。  
  
恢复时，它会从头重放工作流方法，但已持久化的动作直接返回保存结果，不必重新执行。流程也能暂停等待信号或定时器，不持续占用线程。因此，它不只是串联函数的工具，而是具备持久化与故障恢复能力的执行引擎。  
  
最重要的边界：可恢复，不等于绝不重复  
  
Skipper 不能保证下游操作只发生一次。 默认情况下，部分检查点会批量写入；落盘前崩溃，已经完成的动作可能再次执行。即使立即保存，下游调用与检查点也不是一个原子事务。因此，支付、发券等操作仍需开发者保证幂等，避免重复调用产生重复结果。  
  
开源版目前提供 MySQL、SQLite 适配器，多实例生产部署建议用 MySQL；Postgres、DynamoDB 仍在规划。Airbnb 此前自报，内部已覆盖 15 个以上用例，峰值达到每秒 1 万个工作流，但该峰值使用 DynamoDB，不能直接视为当前开源版的性能指标。

![Tweet Image](https://pbs.twimg.com/media/HWzy7KPbwAAsy4u.jpg)

![Airbnb Engineering](https://pbs.twimg.com/profile_images/1922409174929211392/bVosVBme_normal.png)

Airbnb Engineering@AirbnbEng

Skipper is now open source! 🎉   
  
Explore Airbnb’s embedded workflow engine, now available to developers under the Apache 2.0 license on GitHub.   
[medium.com/airbnb-enginee…](https://medium.com/airbnb-engineering/skipper-airbnbs-embedded-workflow-engine-is-now-open-source-78dd354f472b)g

[🔗 View Quoted Tweet](https://x.com/AirbnbEng/status/2120252477799063649)

💬5🔄0❤️2👀279📊4
