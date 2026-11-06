---
title: "Agent swarms will certainly break the data infrastructure we have built for humans.\n\nAgents always n..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 62
published: "2026-11-05T23:32:09+08:00"
link: "https://x.com/omarsar0/status/2118365761022443620"
tags: ["Eon Yukon", "数据基础设施", "Iceberg"]
---

# Agent swarms will certainly break the data infrastructure we have built for humans.

Agents always n...

Eon推出面向Agent的serverless数据引擎Yukon，称基准中算力消耗低于Spark与Flink。

[阅读原文](https://x.com/omarsar0/status/2118365761022443620)

## 内容

Agent swarms will certainly break the data infrastructure we have built for humans.  
  
Agents always need the latest records and the full history to complete tasks correctly.  
  
Take a look at what [@Eon\_io\_](https://x.com/Eon_io_) is building: a new data infrastructure to keep data fresh as it arrives in open Iceberg tables in your own bucket. Agents get context on each table over MCP. In Eon's public benchmark, it used 4x less compute than Spark and 7x less than Flink.

![Ofir Ehrlich](https://pbs.twimg.com/profile_images/2084294815529791489/-2bwTP4a_normal.jpg)

Ofir Ehrlich@OfirEhrlich

What I'm seeing across the industry right now is that the biggest bottleneck to AI adoption isn't model capabilities. It's data infrastructure.  
  
Today, we're expanding the Eon Data Foundation with the launch of Eon Yukon, a new serverless data engine purposely built to change that.  
  
AI agents need fresh, contextualized data to act.   
Specialized models need a continuous feed of data and feedback to improve. Both are still served by a stack, an architecture, and methods built for dashboards:  
  
-Spark and Flink clusters sized for peak, plus compaction jobs to keep tables usable.  
  
-A pipeline and a copy for every consumer, staged bronze to silver to gold.  
  
-Hand-written jobs, wired together by an orchestrator and kept alive by specialists.  
  
The result: shipping data is complicated, risky, and expensive. While coding agents ship apps in hours, they rarely build or run data pipelines. The data is too volatile, and a mistake costs too much.  
  
With Yukon, data moves from ingestion to processing to serving in one continuous flow, without the infrastructure and pipelines traditionally required to connect them.  
  
Events become compacted, sorted, deduplicated Iceberg tables within seconds.  
  
Real-time aggregations run inline, with fully managed state. Agents and applications can access fresh data with sub-millisecond latency through a Redis-compatible API or through our SQL and spark compatible query engine.  
  
Beyond moving and serving data, Yukon makes it continuously understandable - Live column-level statistics, accessible through MCP, give agents visibility into the data. Built-in monitoring, sampling, and data minimization help teams maintain control.  
  
At 1M events/sec and equal freshness, Yukon used 4x less compute than Spark and 7x less than Flink. The benchmark is public: run it yourself with Eon’s ingest-bench.  
  
This is another major step toward our vision of an Autonomous Data Foundation for the AI era, built to both protect enterprise data and unlock its full potential.

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2118357747632627712/vid/avc1/1920x1080/GDinZ9lvftBXq7SM.mp4?tag=29)

[🔗 View on Twitter](https://x.com/OfirEhrlich/status/2118357800648659127/video/1)

[🔗 View Quoted Tweet](https://x.com/OfirEhrlich/status/2118357800648659127)

💬8🔄0❤️24👀4156📊8
