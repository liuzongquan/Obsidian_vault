---
title: "学到了 原来 vitest 有一个 vitest --changed 命令，https://t.co/ry2jtYx0QV\n\n它只会跑 changed files 相关的 tests，内部原理是 Vi..."
source: "Viking(@vikingmute)"
category: "综合"
score: 60
published: "2026-11-18T20:13:27+08:00"
link: "https://x.com/vikingmute/status/2123026797852053861"
tags: ["vitest", "CI测试"]
---

# 学到了 原来 vitest 有一个 vitest --changed 命令，https://t.co/ry2jtYx0QV

它只会跑 changed files 相关的 tests，内部原理是 Vi...

用户分享vitest --changed命令用法，按Git变更文件与import关系只跑相关测试。

[阅读原文](https://x.com/vikingmute/status/2123026797852053861)

## 内容

学到了 原来 vitest 有一个 vitest --changed 命令，[vitest.dev/config/changed…](https://vitest.dev/config/changed.html)  
  
它只会跑 changed files 相关的 tests，内部原理是 Vitest 会让 Git 给出变更文件列表，然后找出 import 了这些文件 的测试文件，只要测试的 import grahp 里面有这个文件，就会运行对应的测试，这个命令非常实用啊

![Viking](https://pbs.twimg.com/profile_images/725179208528322560/TPjU7qop_normal.jpg)

Viking@vikingmute

非常实用的加速 CI 的经验，学到很多新知识，尤其是对加速测试的方式 ：  
  
\* 把测试按照历史耗时智能分片并行跑 ，如果平均分配的话，有可能出现时间消耗非常不一致的情况，所以先记录每个测试的历史耗时，按耗时把测试重新分配，然后让每个分片的总时间尽量接近，这个真的是巧思  
  
\* PR 只跑受影响的测试，根据代码 diff 只执行相关测试，而不是全量，这里执行哪些应该是在 CI 上做静态分析 import graph，然后决定跑哪些  
  
\* 其他还有换工具纯纯提速，tsc 改成 bun check，lint 使用 oxlint  
  
\* 最后就是所有都并行，lint/类型检查/build/test同时跑

[🔗 View Quoted Tweet](https://x.com/vikingmute/status/2122309741825470468)

💬0🔄1❤️4👀872📊2
