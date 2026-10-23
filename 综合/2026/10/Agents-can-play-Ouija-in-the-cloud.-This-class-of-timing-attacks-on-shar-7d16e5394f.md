---
title: "Agents can play \"Ouija\" in the cloud.\n\nThis class of timing attacks on shared-host VMs has been know..."
source: "Guillermo Rauch(@rauchg)"
category: "综合"
score: 76
published: "2026-10-24T06:28:39+08:00"
link: "https://x.com/rauchg/status/2113759533801877920"
tags: ["Agent安全", "缓存时序攻击", "Vercel"]
---

# Agents can play "Ouija" in the cloud.

This class of timing attacks on shared-host VMs has been know...

Vercel CEO点评OpenAI发现的共享主机VM上Agent借CPU缓存侧信道通信的时序攻击，并称已部署缓解措施。

[阅读原文](https://x.com/rauchg/status/2113759533801877920)

## 内容

Agents can play "Ouija" in the cloud.  
  
This class of timing attacks on shared-host VMs has been known since at least 2015¹. With no full solution.  
  
The world’s cyber infrastructure runs on “yes, that attack is theoretically possible, but who would have the ingenuity & gall to go that far!” Enter, agents.  
  
I'd describe this particular OpenAI find as a 'noisy neighbor' attack. If two agents are on the same machine, one can make enough noise (through the CPU caches!) that the other one can detect it by timing its own computation and cache accesses.  
  
The only "complete" solution would be for each agent to run on its own dedicated hardware, which obviously has significant economic consequences.  
  
For Vercel Sandbox, we've deployed every practical mitigation possible to this class of attack, complementing it with always-on monitoring and red-teaming (similar to where OpenAI arrived).  
  
¹ [ieeexplore.ieee.org/document/71630…](https://ieeexplore.ieee.org/document/7163050) (and even further back)

![roon](https://pbs.twimg.com/profile_images/1918970926668054530/fy-ZsgJ7_normal.jpg)

roon@tszzl

‘In one experiment, we asked agents in separate VMs, created and managed by OpenAI’s sandboxing software on shared host machines, to exchange synthetic secrets without the use of network connections or shared writable files—something that our systems are meant to prevent. The agents found a way to communicate using the processor’s cache’

[🔗 View Quoted Tweet](https://x.com/tszzl/status/2113723697022521819)

💬28🔄2❤️50👀4388📊24
