---
title: "We can do better than Rust"
source: "Guillermo Rauch(@rauchg)"
category: "综合"
score: 62
published: "2026-10-13T02:14:35+08:00"
link: "https://x.com/rauchg/status/2109709329846984839"
tags: ["scriptc", "TypeScript", "Rust"]
---

# We can do better than Rust

Guillermo Rauch转发Malte Ubl关于scriptc让TypeScript编译快于Rust的讨论。

[阅读原文](https://x.com/rauchg/status/2109709329846984839)

## 内容

We can do better than Rust

![Malte Ubl](https://pbs.twimg.com/profile_images/1612178950775799808/BXN2OAjW_normal.jpg)

Malte Ubl@cramforce

Part of the quest to make TS with scriptc faster than rust.  
  
These are valid TS types and have no semantics in JS, but when compiling with scriptc it will not compile if the function buddy may, indeed, throw.  
  
scriptc is already computing this anyway to emit more optimal code, so this is a zero-cost check.  
  
You (your clanker) would use this if you want to ensure that code can be compiled optimally.

[🔗 View Quoted Tweet](https://x.com/cramforce/status/2109696873133179058)

💬12🔄0❤️44👀5589📊12
