---
title: "24KB 纯汇编系统，开机直接跑 Qwen3-0.6B"
source: "AINLP"
category: "人工智能"
score: 80
published: "2026-11-29T20:59:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457821&idx=1&sn=d5c620f921660a0f2ca729db42d4b65c"
tags: ["llm.asm", "Qwen3-0.6B", "裸机汇编"]
---

# 24KB 纯汇编系统，开机直接跑 Qwen3-0.6B

开发者开源 llm.asm，24KB 纯汇编内核在无操作系统的裸机上运行 Qwen3-0.6B，裸机推理速度高于 Linux 下的 llama.cpp。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457821&idx=1&sn=d5c620f921660a0f2ca729db42d4b65c)

## 内容

原创 NLPer 2026-11-29 20:59 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c00fa783&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvkLF1TaPVTAbiaLUad052iaYqCnX212g68HWGx0PwdvMNrbVnFKib6O88yzLiaWNhulwLaCWJVZ7Zk68jbaXsnBjdGN8icWdzVlFUvM%2F0%3Fwx_fmt%3Djpeg)

开机就是一台聊天机

开发者 Alexey Fateev 最近把 Qwen3-0.6B 装进了一套自己写的操作系统。系统启动后，屏幕上直接出现 `asm-llm>`，敲一句问题，千问就在本机 CPU 上回答。

这套系统属于他的开源项目 **llm.asm**。内核用 x86-64 汇编写成，编译后只有 **24,252 字节**，里面没有 Linux、Windows，也没有 C 运行库。模型另占约 **614MiB**，启动器把它装进内存，推理器接手计算。

作者还拿出了速度对比：同一台 AMD EPYC 7642 上，裸机版用 16 个虚拟 CPU 跑到 **134.94 token/s**，Linux 下的 llama.cpp 是 **103.03 token/s**。

![Alexey Fateev 的项目介绍](https://wechat2rss.bestblogs.dev/img-proxy/?k=64565731&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvleR4L5qoBR6ticPbju5cJdrVsSG6yBgLia7jCAUnrp6H2cdEQmFibVVkVmgG44wprZZwp3qcnjew5jrhLYoxM1cz4GAvCuUI1bY4%2F640%3Ffrom%3Dappmsg)

## 开机就是聊天机

llm.asm 的裸机版看起来很像一台老电脑。没有桌面，没有浏览器，只有彩色启动信息和一个字符终端。

![早期构建的裸机终端](https://wechat2rss.bestblogs.dev/img-proxy/?k=1047d8f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvl71KaeQrM3zgbce9sFNUGYSQ5JmyY5XH6RsXJia9FdFiaCFlNJZhnmIfKlCia4SWDFMrYYgle3Fw4ZSYllwV9BlHU9sAFRibNcego%2F640%3Ffrom%3Dappmsg)

早期构建的裸机终端

它保留多轮对话的 KV cache，后续只计算新输入。默认上下文是 2048 token，快满时会清空缓存，重新开始。

想让 Qwen3 思考，可以输入 `/think`；想直接回答，用 `/nothink`；`/clear` 清除对话，`/quit` 则直接关机。

作者把它做成启动 ISO，放进一台 **12 核、2GiB 内存、没有虚拟硬盘的 Proxmox 虚拟机**。内核和模型随 ISO 加载到内存中运行。

在项目提供的实机界面中，千问解释 CPU cache，生成速度是 **55.43 token/s**；接着回答一道苹果数量题，速度是 **53.66 token/s**。这台机器用的是老款 Xeon E5-2670 v3。

![Proxmox 虚拟机中的实际聊天画面](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab0c3a3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkHldpBYyjqcOfRcvQXR7taHmcO9QJ9EmFb0wukuVv7xt8icgv0wcCwOmybWhRfA0I39Dlu2ul0EibPC4tp135ALxAO7kabP7WJY%2F640%3Ffrom%3Dappmsg)

Proxmox 虚拟机中的实际聊天画面

## 先把推理器写进14KB

这个项目的第一步，其实还在 Linux 里。

Fateev 先用 NASM 写了一套 Qwen3-0.6B 推理器，编译后是一个 **14,712 字节的静态可执行文件**。分词、矩阵乘法、注意力、采样，都在汇编代码里。程序通过 Linux 系统调用取得内存、创建工作线程和读写终端，不链接 libc。

模型需要先做一次离线转换：把 Hugging Face 上的权重和 tokenizer 导出成自己的 `.asmbin` 格式，权重按 Q8\_0 量化，数据按计算需要排好并对齐。当前 v2 格式用 FP16 保存量化缩放系数，文件约 614MiB；旧格式约 649MiB，上面的早期终端图用的就是旧格式。

收到一句问题后，推理器先做 BPE 分词，再跑过 Qwen3 的 28 层网络，算出下一个 token，采样后继续生成。已经算过的注意力状态留在 KV cache 中。

等这套核心能在 Linux 上独立工作，第二阶段便可以保留它，换掉外围的运行环境。裸机版与 Linux 版复用同一批数学、分词和 Transformer 汇编文件，另外补上启动、内存、多核和输入输出代码。

## 内存和CPU自己管

一台机器开机，不会自动知道怎样运行 Qwen。llm.asm 先借助 GRUB 或 QEMU，把内核和模型作为两个模块装进内存，再进入自己的启动代码。

启动代码切到 64 位模式，检查 AVX2、FMA、F16C 等指令支持，建立页表。模型已经在某个物理地址上，推理器直接使用那里的数据，不再复制一整份权重。

它还会从可用内存里划出约 **449MiB**，供 KV cache 和计算临时缓冲区使用。

内存映射也做了专门选择。它使用 **2MiB 大页**覆盖前 4GiB 地址空间。生成一个 token 要反复读取大量权重，大页可以减少地址翻译涉及的页表项和查询压力。这套映射简单直接，也把当前实现的内存布局限定在了这一范围内。

接着是多核。Linux 版可以让内核替它管理线程；裸机版需要自己通过 APIC 唤醒其他 CPU 核心，再把矩阵乘法和注意力计算分成若干份，交给不同核心执行，完成后同步。

输入输出同样只做眼前需要的部分：VGA 字符显示、PS/2 键盘和串口。终端上的字符直接写入显存，键盘按键变成输入，串口也能收发文本。

## 速度来自两层优化

作者在 AMD EPYC 7642 上，用同一份 Qwen3-0.6B Q8\_0 权重，输入 34 token、生成 64 token，做 CPU 推理对照。16 线程或 16 vCPU 的结果如下：

| 运行方式 | 生成速度 |
| --- | --- |
| llama.cpp Linux | 103.03 token/s |
| llm.asm Linux | 121.86 token/s |
| llm.asm 裸机 KVM | 134.94 token/s |

默认的 `FAST_Q8=1` 路径，除了量化权重，也会把当前输入向量量化成 INT8，再用 AVX2 做整数点积。一个输入向量会被多行权重反复使用，量化一次后可以重复参与计算。

Q、K、V 投影及部分前馈投影合并处理，KV cache 按访问方式连续排列，线程之间的同步也尽量减少。它围绕这个模型和这套 CPU 指令逐项优化，没有承担通用框架的全部适配工作。

裸机版又换了内存映射和调度方式，作者把其中一部分收益归于 2MiB 大页。

## 长输入还有代价

社区已经有人把项目拉下来复现。

一位开发者在 Ryzen 7800X3D、WSL2 环境中，确认了可执行文件大小、裸机启动、多轮对话，以及若干提示下 Linux 版与裸机版的输出一致。但他的 Linux 版对照，平均只比 llama.cpp 快约 5%，没有重现作者那台 EPYC 上的提速幅度。

另一份 Core Ultra 9 285H 的 Linux 版复现中，4 线程时 llm.asm 比 llama.cpp 快约 28%，开到 8 线程后却明显掉速。报告者怀疑与工作线程忙等和可用 CPU 的关系有关，并尝试缩短自旋等待。

还有一个更影响使用的区别：**读长提示词时，llama.cpp 更快。**

llm.asm 当前按 token 逐个预填充，主要做矩阵与向量相乘；llama.cpp 能把多个输入 token 合成一批，做更高效的矩阵乘法。前面每秒生成一百多个 token，衡量的是逐字输出，长文读完要等多久是另一回事。

在 Ryzen 那份复现中，1224 token 的输入让汇编版预填充花了约 38 秒。短问答很利落，塞一篇长文进去，等待可能集中在开头。

## 最后

项目提供了 QEMU/KVM 路径，要求 x86-64 CPU 支持 AVX2、FMA 和 F16C。可以先按仓库说明下载 Qwen3-0.6B，再导出权重：

```
python3 scripts/export_weights.py \  
  --model-dir models/qwen3-0.6b-bf16 \  
  --out models/qwen3-0.6b-q8_0.asmbin \  
  --scale-dtype fp16
```

然后构建并启动：

```
make os FAST_Q8=1  
make os-check  
make os-run MODEL=models/qwen3-0.6b-q8_0.asmbin SMP=16
```

准备和构建仍在宿主系统中完成；启动后的虚拟机里，才是这套自己的操作系统。默认分配 2GiB 内存，进入 `asm-llm>` 后就可以开始聊天，线程数可按机器调整。

已经有人沿着它继续做了。下游项目 **ringzero** 用 Rust 写裸机内核，接入 llm.asm 的汇编推理代码，又加入更大模型、批量预填充、工具调用和检索记忆。

喜欢折腾底层的，可以从 llm.asm 这套更小的实现读起：从开机入口走到第一个 token，启动代码、内存布局和矩阵计算都在仓库里。

## 参考链接

* llm.asm 项目与裸机运行说明：<https://github.com/alesha-pro/llm.asm/tree/main/02-baremetal-os>
* Linux 汇编推理器与基准：<https://github.com/alesha-pro/llm.asm/tree/main/01-qwen3-inference>
* 启动代码：<https://github.com/alesha-pro/llm.asm/blob/main/02-baremetal-os/boot.asm>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f2fe3cec&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650457821%26idx%3D1%26sn%3Dd5c620f921660a0f2ca729db42d4b65c)
