---
title: "飙升40%，Multi-Agent可靠自动漏洞修复"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-10-23T09:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512924&idx=2&sn=2cd8df8b78da692d281c62ba4c7416a7"
tags: ["EviRepair", "多智能体", "漏洞修复"]
---

# 飙升40%，Multi-Agent可靠自动漏洞修复

南大与上海AI Lab提出EviRepair，以证据审查多智能体先诊断后生成补丁，提升自动修复可靠性。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512924&idx=2&sn=2cd8df8b78da692d281c62ba4c7416a7)

## 内容

PaperAgent 2026-10-23 09:00 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08f9289c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBic3PAIc87cM2fsgFMIrykbUU4ibvia1FpnAApa1icGGM3nEjKGYQ6TYUNdwO7sOsYDwrwHBsibovsXZQNNNNWneCP9GwUHtdIqDmw%2F0%3Fwx_fmt%3Djpeg)

让LLM自动修复软件漏洞，**难点**往往不在能不能改代码，而在于它是否真的弄清楚了漏洞从哪里来、攻击路径是什么，以及修复后哪些正常行为必须保留。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c6b659d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCtBPAvbRylXA9Bp9nIvfFQDRXnas0PZmLPXicQxNNZK6WDvr9KUEkYdL7bMAkpXrMSdO3dfpApUxPMhZTK9DLxiawKfRn61Xu3k%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**南大&上海AI Lab等的EviRepair** 的核心做法很简单：在生成补丁之前，先让多个智能体分别收集证据，再由审查智能体检查这些证据是否彼此一致；补丁生成之后，还要依据同一份漏洞模型进行独立验证。

![单智能体、普通多智能体与 EviRepair 的流程对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=937aaa6a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBH0n5orFWaMbibDcGdrT6dKKazicCI9Uuoh4hAFOhTN5fmdfQxCFsAVz9pXhic66rPBYibFypiaAcJvyY8EQxI8WEeicwHkZvzVYCY8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

单智能体、普通多智能体与 EviRepair 的流程对比

单智能体容易出现上下文负担过重；普通多智能体能够分担任务，却可能留下证据缺口和结论不一致；**EviRepair** 则在诊断和补丁生成两个阶段都加入了审查环节。

## EviRepair：先进行漏洞诊断再进行补丁合成

EviRepair 将整个修复过程拆成两个阶段：**漏洞诊断**和**补丁合成**。两者之间通过一份经过审查的“漏洞模型”连接起来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35009fe7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBFeib8wwiaoic8tGFd54SjawI97vgB6UiaOib4ekHl3qQq05G2uCNk1wgCXZxSmxsRY1CibJjKzmp7nkm5YCkMufa3eFwzv8FVTp0aE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

### 第一阶段：先确认漏洞到底是什么

漏洞诊断阶段不会把漏洞报告中的描述直接当成事实，而是把它视为需要验证的假设。分析协调智能体首先阅读漏洞报告和代码仓库，提出可能的入口点、危险操作和漏洞类型，然后并行分派三个专门的智能体：

* **可达性分析智能体**：检查攻击者可控制的输入是否真的能够沿着代码路径到达危险操作；
* **漏洞复现智能体**：构造可执行的复现程序，观察漏洞在修复前的行为，并定义修复后应该满足的运行时条件；
* **边界分析智能体**：判断哪些输入必须被阻断，哪些合法输入和原有行为必须保留。

### 第二阶段：再根据漏洞模型生成补丁

诊断阶段最终形成一份漏洞模型，包含五类信息：

1. **根因**：漏洞发生的位置和机制；
2. **攻击路径**：可控输入经过哪些代码转换后到达危险操作；
3. **运行时判定条件**：如何复现漏洞，以及如何判断修复后行为正确；
4. **安全边界**：哪些危险输入必须被阻断；
5. **应保留行为**：哪些合法输入和兼容性要求不能受到影响。

## 证据审查显著提升修复效果

PatchEval 和 SEC-bench 两个基准上进行了实验。PatchEval 包含 230 个漏洞修复任务，覆盖 Go、Python 和 JavaScript；SEC-bench 包含 300 个真实世界安全任务，其中既有 CVE 漏洞，也有 OSS-Fuzz 任务。实验比较了 EviRepair、Codex 和 OpenCode，并更换了三个不同的语言模型作为底层模型。

论文采用 **Resolved Rate** 作为主要指标，也就是生成的补丁通过基准隐藏测试的任务比例。结果显示，在三个底层模型上，EviRepair 在两个基准上的总体表现都更高：

![表 1：不同智能体配置在PatchEval和SecBench上的漏洞修复结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a69720a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDlyBznqfmWSMEC0XIlxrsmm3NsdIrucK2Xic7wzcylIuRkTwTdMG2zvIaxKbSbtbUaiawCPbOoc6u06WJj8YNjXic0rfnmIzZBibM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表 1：不同智能体配置在PatchEval和SecBench上的漏洞修复结果

从不同底层模型的结果来看，EviRepair 的优势也较为稳定。尤其在 SEC-bench 的 CVE 子集上，漏洞报告通常不能直接指出真正的根因，系统需要自己重建攻击路径和安全边界；这正是证据诊断阶段发挥作用的地方。相较之下，OSS-Fuzz 任务通常已经提供了更明确的崩溃信息，因此各系统之间的差距相对较小。

![图 3：不同智能体系统在两个漏洞修复基准上的平均表现对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4741204&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBeJ0eAichjRV9Xpl5PNHJiaBsRVFaD6JmyOpYRCicWjyyVcicZFgmdVcibic5cribQlGGrxJC88UhOqFoRZSttlU3Vm7V7BC9UIP5ibM4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 3：不同智能体系统在两个漏洞修复基准上的平均表现对比

## 消融实验：两个审查阶段缺一不可

为了确认提升来自哪里，作者将诊断阶段或补丁合成阶段分别替换为单智能体流程，并在两个阶段都替换为单智能体端到端流程。使用 GLM-5.2、在 PatchEval 上的结果如下：

![表 2：EviRepair 两阶段多智能体流程的消融实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d378173&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCEqjXxueJWaE4gYeU4dBbxPicMzLY0Mva2erziax8HIHV99X2ibIDJ5rDhFkBflIPofFSgwvW9cYIp2tx5TYSjINpr1cuXKE1oyo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表 2：EviRepair 两阶段多智能体流程的消融实验

这组实验说明，EviRepair 的收益并不只是来自“多调用几个模型”。诊断阶段的证据审查负责减少错误漏洞理解，补丁阶段的独立审查负责检查修复是否真正满足安全边界和兼容性要求。两种检查彼此配合，能够让前一阶段遗漏的问题在后一阶段被重新发现。

```
EviRepair: Evidence-Driven Agents for Reliable Vulnerability Repair  
https://arxiv.org/abs/2610.13491  
https://github.com/lly-s/EviRepair
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8a60ff2c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512924%26idx%3D2%26sn%3D2cd8df8b78da692d281c62ba4c7416a7)
