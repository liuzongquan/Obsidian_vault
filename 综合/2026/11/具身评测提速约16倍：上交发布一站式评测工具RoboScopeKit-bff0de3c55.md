---
title: "具身评测提速约16倍：上交发布一站式评测工具RoboScopeKit"
source: "新智元"
category: "综合"
score: 82
published: "2026-11-25T17:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652745183&idx=3&sn=eaf3306d057eab82672904a997f934f7"
tags: ["RoboScope Kit", "VLA评测", "上海交大"]
---

# 具身评测提速约16倍：上交发布一站式评测工具RoboScopeKit

上海交大MINT实验室在arXiv发布具身评测工具RoboScope Kit，用统一Python类适配10+仿真Benchmark，评测提速约16倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652745183&idx=3&sn=eaf3306d057eab82672904a997f934f7)

## 内容

新智元 2026-11-25 17:40 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0bb06dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYUeC8lknhcicPb2Cs6dCY9Q0TPXEib46aKwTaf1Ldmicu5CeicsND4JpJgEcfNaQnaDQybaF1UclJQLSMibDdhszFLAkXoxm2AyribAc%2F0%3Fwx_fmt%3Djpeg)

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

视觉-语言-动作（VLA）模型的研发高度依赖仿真评测。无论是比较两个训练检查点、切换随机种子，还是观察训练中途的泛化表现，研发人员都要在LIBERO、RoboTwin、CALVIN、RoboCasa、RoboDojo等仿真Benchmark上，把几百到几千个回合完整重跑一遍。

在实际研发闭环中，这一评测环节主要面临两个瓶颈：

**1、****对接繁琐。**每个Benchmark都有独立的启动脚本、相机命名、观测格式与动作约定，每个模型家族又带着各自的预处理与推理流程。要把多个模型放到多个Benchmark上横向对比，每一对组合都得单独编写和维护一份适配代码，换一个环境就要重来一次。

**2、等待漫长。**以公开的StarVLA检查点为例，按官方评测流程，单张RTX 4090跑完500个LIBERO-Long回合需要49.8分钟；换到RoboTwin Easy，单张RTX 4090跑500个回合需要7.0小时。按标准协议跑满5,000个回合（50任务×100回合），哪怕动用四张RTX PRO 5000并行，也要连续跑上17.5小时——傍晚提交任务，等到第二天中午才能拿到结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**RoboScope Kit**

**一站式具身评测工具**

上海交通大学人工智能学院MINT实验室（赵波团队）在arXiv发布技术报告，推出一站式具身评测工具**RoboScope Kit**（下称Kit）。

研究者为模型写一个Python类，就能在所有提供其所需观测的Benchmark上评测；Kit的适配器已覆盖10+个主流仿真Benchmark，包括LIBERO、LIBERO-Plus、LIBERO-Pro、RoboTwin 2.0、RoboDojo、CALVIN、RoboCasa GR-1 Tabletop、RoboCasa365、SimplerEnv、MetaWorld MT50、RLBench、robomimic等，并可持续扩展。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=efabef80&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVhPqLRhMXsp5WYzlzA15IJia9enU6WZjUIe13dWnMQU7TibuWpaiaKBsBSYnPmIQ9zicR7fcoUINdltEdbovHicIpt4TwVSic64L4VM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**报告链接：**<https://arxiv.org/abs/2611.03850>

**项目主页：**<https://mint-sjtu.github.io/RoboScope-Kit/>

**MINT实验室：**<https://mint-sjtu.github.io/>

**代码链接：**<https://github.com/MINT-SJTU/RoboScope-Kit>

按纯评测时间统计，Kit在三组核心测试中的表现如下：

• **LIBERO-Long 500回合（单张RTX 4090）：比StarVLA官方评测快6.2倍**，开启CUDA MPS后耗时从49.8分钟降至8.1分钟，比RLinf快3.8倍、比vla-eval快2.1倍。

• **RoboTwin Easy 500回合（单张RTX 4090）：比StarVLA官方评测快13.2倍**，耗时从7.0小时降至31.9分钟，比vla-eval快7.3倍、比RLinf快2.2倍。

• **RoboTwin Easy 5,000回合标准协议（四张RTX PRO 5000）：比StarVLA官方评测快15.8倍**，耗时从17.5小时缩短至66.4分钟，全部5,000个回合的成败与终止步数与官方评测一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5545fc93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUz3DbFh173Hf4vdTWMW8MRLSH9t3YflJmvZOicJEiaRkX7rSvibBjLKPKl0yvEuW9nmiakcLcnnCNK44ryOlCrP1603ykf3xia7JgM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RoboScope Kit系统总览：模型检查点与Benchmark套件接入统一的评测运行时

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**一次接入，处处可评**

Kit把每个模型封装成一个Policy类：加载检查点、保留模型自带预处理，并声明三件事——需要什么观测、一次输出几步动作、隔几步读一次新观测。

每个Benchmark通过适配器接入，任务定义、初始状态、终止条件和打分继续由Benchmark自带评测器执行。评测前Kit自动核对两端接口是否匹配，运行中逐条检查观测和动作的类型与维度，避免静默跑错。

每个模型和每个Benchmark各接入一次，M个模型、N个Benchmark的对接从M×N份减少到M+N份。下面是Kit仓库中的UserPolicy示例，以LIBERO的libero\_10为例：

```
import numpy as np  
  
  
from roboscope_kit import ActionChunk, BenchmarkName, Policy, PolicyCapabilities, run  
  
  
class UserPolicy(Policy):  
    def load(self, context):  
        self.model = load_model(context.checkpoint_path)  
        return PolicyCapabilities(  
            supported_benchmarks=(BenchmarkName.LIBERO,),  
            required_features=("images.primary", "state.proprioception"),  
            supported_suites={BenchmarkName.LIBERO: ("libero_10",)},  
            supported_action_chunk_sizes=(1,),  
        )  
  
  
    def act(self, observation):  
        return ActionChunk(np.asarray(self.model.predict(observation.features), dtype=np.float32))  
  
  
if __name__ == "__main__":  
    run(UserPolicy())
```

示例中的load\_model和model.predict代表模型自己的加载与推理方法，接入时需要按实际模型实现。

接入其他Benchmark时，Policy只需声明支持范围。新增一个Benchmark只需补充适配器、任务套件清单和环境构建脚本，已有Policy不用改动就能直接评测。

有些模型推理时要记住上一步状态（比如X-VLA需要读入上一段动作的末端位姿）。Kit支持按回合编号（episode\_id）隔离保存状态，同一个模型实例就能同时服务多个并发回合且互不干扰。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**两种加速方法**

**运行时优化和调度**

面对动辄七八个小时甚至跨夜的评测，大家最先想到的往往是模型推理太慢，但打开显卡监控一看，RTX 4090大部分时间几乎处于闲置状态。团队顺着评测链路把每一毫秒拆开计时，找到了两处主要瓶颈：

**1、评测流程在做重复工作。**

在单张RTX PRO 5000上剖析StarVLA的RoboTwin官方评测（100个回合），每个回合都重建仿真引擎和渲染器，并先用专家轨迹校验种子（占6.9%），场景搭建占5.2%，按任务重启策略服务还额外增加5.3%墙钟时间；控制循环在每个物理步内重复求解相同的被动力。

更重要的是，主流VLA一次输出一段动作，RoboTwin上的StarVLA检查点一次输出16步，官方评测器却每一步都渲染**4路相机画面**（单次渲染约42毫秒，占评测器时间的**43.5%**），而模型只读取其中**3路**，且每16帧里只读1帧——100个回合共渲染37,064次观测，只有2,346次被策略读取，**93.7%**的渲染从未被使用。

**2、****硬件在空转。**

StarVLA自带的LIBERO评测里，一个仿真进程和一个模型轮流执行。仿真和每一步的观测、动作处理在CPU上占评测器55%的时间，这期间模型在等待；模型推理时仿真进程在等待。一次推理55毫秒，其中GPU执行计算的时间为26毫秒，整个评测中GPU平均利用率为14.3%。

Kit用两种方法分别解决：运行时优化去掉单次评测进程内部的多余开销，调度让CPU和GPU并行工作。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**方法一：运行时优化**

Kit针对RoboTwin评测流程内部的运行开销做了一系列优化：

**复用仿真引擎和渲染器。**每个评测进程只创建一次SAPIEN引擎和渲染器，供它运行的所有回合使用；在5,000回合等长运行中，释放已完成任务的场景显存以防显存耗尽。

**跳过重复的专家校验，按需加载运动规划器（cuRobo）。**RoboTwin官方评测在每个回合开始前，会先跑一遍专家演示来校验随机种子是否可解，为此还要启动较重的运动规划器cuRobo。

Kit直接读取预先校验好的种子缓存，省去每次的专家校验；在此基础上，关节角控制本身不需要运动规划，Kit直接跳过cuRobo初始化（在三回合对照实验中，准备时间从45.2秒降到1.4秒），而末端位姿控制仍需运动规划，改为每个评测进程复用同一个cuRobo规划器，避免反复初始化。

**精简控制循环。**官方控制循环在每个物理步内重复计算相同的被动力，Kit把这份冗余求解合并为一次。

**动作边界观测与按需相机渲染。**模型一次输出16步动作，只在第1步读取观测。Policy把观测步长声明为16后，Kit只在每段动作的边界渲染新观测，物理仿真、动作执行和成功判定仍按原生频率逐步进行；在单卡对照实验中，渲染的画面从2,100帧减少到132帧，吞吐提升**2.5倍**。同时，Kit只渲染策略实际读取的3路相机（跳过未使用的前置相机，图像与官方逐比特一致）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea7b7f44&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUOKmP9WREzcEFJSeMK8Iw4S1rAFzjLjHvsCEzvVNb7q54fibelCvul6iclczhHww7icibtjQ8jcibQdhibNHYfPWgjh2VnjsBBxprGQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

动作块长为16步时，RoboTwin官方评测器每步渲染4路相机，93.7%的观测从未被策略读取

为了剥离模型推理耗时、单独看运行时优化的收益，团队在一张RTX 4090上用不跑推理的占位策略逐项叠加上述改动，RoboTwin吞吐从每秒8.88步升到32.38步（3.6倍）。

在四张RTX PRO 5000（4个仿真进程、4个模型副本，下称K4/g4）上用真实的StarVLA模型评测100个RoboTwin Easy回合，上述运行时优化合起来把评测时间从1,349秒缩短到552秒（快2.4倍），每个回合的成败和终止步数都与官方一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2625d89a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXcA8mRBqUpfIIdEQu3EnP8clLfwUJMgCxFiax3Yb4pwDFicibqVMNhVFnsZ0MDmB5gkbxF4VzEC9Q1qAJu0BPqahOtw4GOpiaxZyw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RoboTwin单卡运行时优化逐项叠加的吞吐（使用不跑推理的占位策略）

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**方法二：调度**

**仿真和推理分开扩展。**Kit把仿真进程和模型拆成两个独立的资源池：仿真进程（数量记为K）按CPU核数扩展，模型副本（数量记为g）按GPU显存和算力扩展，多个仿真进程共享同一个模型副本。

仿真进程和模型副本各自独立运行，Benchmark和模型可以使用各自的Python环境；不论运行多少个仿真进程，显存里只放g份模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a65bdab5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXdoibkThsGmXD9Rc0p5LxM12ovTZ4G5g76UXDsNK2AGhnBAiatRQYhrM3GZdWVZHsUyhhgBlYuSHHvlV41nmDg40ubM3K9m6MH8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不同仿真器和模型副本数量的运行时间线

时间线按剖析参数生成；图中的时间和利用率来自LIBERO-Long的50回合实测。

在完整500回合的LIBERO-Long评测中（单张RTX 4090），12个仿真进程共用1个模型副本时，GPU平均利用率为46.3%；加上第二个副本，利用率升到87.7%，评测时间从1,216秒缩短到748秒（快1.6倍），显存峰值为25.0GiB。

**并发数自动选（Autotuning）。仿真进程和模型副本的数量需要联合确定：进程太少无法充分利用显卡算力，过多则会竞争CPU资源或导致显存溢出。只放1个模型副本时，仿真进程增加到4个后吞吐便停留在每秒112–114步；加到2个副本后，K12/g2的吞吐达到K1/g1的4.8倍，K16/g4进一步达到5.3倍。**

最优配置随模型、Benchmark和机器变化。Kit内置的并发搜索通过真实任务进行短时探测，自动找到最快的K/g组合，并在预测显存不足时自动下调并发数。

在LIBERO-Long上，Kit只探测7组配置（对比18组完整网格搜索），不开MPS时选出K12/g3（距网格最快差1.2%），开启CUDA MPS后直接命中网格最快的K16/g4；在四张RTX PRO 5000的RoboTwin Easy上，搜索自动选出K60/g8。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3b3f99a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUmQAdia2q74ibaRia61TITmoCYbq3g9aHXMMNbia0AdoDZjD85zia29DpPLW8RwEFcXsFIl21wDicmEK0qicjBOPHTJ1PQiauLe9vHH9w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一个模型副本时，仿真进程加到4个后吞吐不再增长；12个仿真进程配2个副本的吞吐达到K1/g1的4.8倍

**多GPU、多实例一起跑。**

一台机器有多张GPU时，Kit可以把模型副本分布到不同GPU（例如四张RTX PRO 5000上K32/g4吞吐达到单卡K8/g1的**4.0倍**）。

任务更大时，还可以用多个GPU实例一起评测：每个实例负责一部分任务，跑完后将结果合并成一份报告。团队已经在评测平台上用四个实例并行完成MetaWorld MT50的2,500个回合。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8f3bb4e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXGcQ0c3GHuV3rCwpgRyicccXrMCIZFh1Q6qu8sIMEMIox5GTGsjVEawT5QbhTeYjPFCJDA2aK72oGiaTHUAAvxcVR8ykKe4Ml40%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

多GPU实例分头评测，最后将结果合并为一份报告

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**实验结果**

以下所有跨系统与四卡对比均统一按**纯评测时间**统计（不含模型加载、进程启动、搜索/调优和清理）。

**LIBERO-Long（单张RTX 4090，500回合）：快6.2倍**

团队在一张RTX 4090、12个CPU核上，用同一检查点、同一批500个回合，对比Kit与三套评测系统：StarVLA官方评测、RLinf和vla-eval。RLinf和vla-eval使用各自离线调优后的配置，每套系统各跑三次。不开MPS时，Kit的并发搜索选出K12/g3，用时11.2分钟（671秒），比StarVLA官方评测快**4.4倍**，比RLinf快**2.8倍**，比vla-eval快**1.5倍**。

开启CUDA MPS后，搜索选出K16/g4，用时8.1分钟（485秒），比StarVLA官方评测快**6.2倍**，比RLinf快**3.8倍**，比vla-eval快**2.1倍**，比不开MPS时再快**1.4倍**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aac747cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWXQyreFTO0B4BpibickW6I0Ce5ppVTvZBjGQEz8rJETiaYX8dbEQSCVmz3YXPoIfyicqB5u1Fll6UyojsFOKxrNy8LQCmmWx4al70%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同一检查点、同一批500个LIBERO-Long回合的评测耗时比较

**RoboTwin Easy（单张RTX 4090，500回合）：快13.2倍**

在一张RTX 4090、20核配额上，团队用同一检查点与同一批500个回合（50任务×10回合），将Kit与StarVLA官方评测、vla-eval和RLinf正面对照。Kit自动搜索选出K8/g1，用时**31.9分钟（1,916秒）**，吞吐110.2步/秒，比StarVLA官方评测快**13.2倍**，比vla-eval快**7.3倍**，比RLinf快**2.2倍**。

有意思的是，vla-eval的GPU利用率高达85.1%，总耗时却排在倒数第二：它的9个分片各自独立启动引擎和渲染器，每一步都全量渲染，显卡大量时间花在渲染模型并不会读取的画面上；Kit则共用渲染器，每16步只渲染1次。StarVLA官方评测逐回合运行并为每个种子重做专家校验，仅这一项就占了3,177秒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ed3ed75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYU4o2Xte4I10AbAfoRkmB8H9Vw9kpFVxJGXpsccq7S5wW4YiczCngffKGg0icgQdRDspGAhzDCNW0yRtAmmeBKTwCdLMfhK51NEI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RoboTwin Easy 单张RTX 4090（500回合）跨系统评测耗时对比

**RoboTwin Easy（同机四张RTX PRO 5000，标准5,000回合）：快15.8倍**

在配备四张RTX PRO 5000的同一台机器上，团队将Kit与StarVLA官方四卡评测（每卡一个评测进程）直接对比标准5,000回合协议（50任务×100回合）：StarVLA官方评测耗时17.5小时（63,036秒）；Kit使用自动搜索选出的K60/g8仅用66.4分钟（3,985秒）完成，快15.8倍（稳态吞吐575步/秒），全部5,000个回合的成败与终止步数和官方一致（2,313/5,000，成功率46.3%）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=265ba947&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWicUeee4wiaZgibQ53mONhVsVF33bnbPWhSzicvquQ1FnQbzydmYIcYbxFfAjVoNN1Q2VPnXsry8KTPVsv1Z0DBFrrTFWBicg9iaAibQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RoboTwin Easy 四张RTX PRO 5000（标准5,000回合）评测耗时对比

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**与官方评测逐回合一致**

研究人员在LIBERO-Long和RoboTwin Easy上逐个回合比对了评测结果：

**在LIBERO-Long上**

单进程（K1/g1）下Kit的500个回合成败与官方评测三次结果逐一相同。高并发下，Kit成功率为89.9%（官方90.2%，差0.3个百分点），97.9%的回合与官方一致（开MPS时为96.5%），与Kit自身多次复跑的97.8%–99.0%接近。

**在RoboTwin Easy上**

无论是单张RTX 4090上提速13.2×的500回合（232/500），还是四张RTX PRO 5000上提速15.8×的标准5,000回合（2,313/5,000），RoboScope Kit每一个回合的成败和终止步数都与官方StarVLA评测100%一致。作为对比，单卡500回合上vla-eval同样做到500/500一致；RLinf在该评测中对动作取了均值，成败一致率降到86.8%，终止步数一致率只有57.4%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**一个类、一条命令**

用Kit评测一个模型分三步：

安装：执行pip install roboscope-kit装好Policy接口、运行时和各Benchmark的适配器；仿真器、数据集和官方评测器仍由各Benchmark提供。仓库附带StarVLA和X-VLA的完整示例。

**接入：**写一个Policy类，实现load和act，同一个类可直接用于其他提供所需观测的Benchmark。

**运行：**一条命令指定Benchmark、任务套件、检查点和输出目录即可启动。Kit会自动探测并缓存最优并发配置，跑完后将逐回合记录、指标与资源报告写入输出目录。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**写在最后**

具身模型的迭代速度越来越快，评测不应成为拖慢实验迭代的瓶颈。RoboScope Kit把模型接入、仿真优化、并发调度和结果记录做成了一套开箱即用的工具——写一个Policy类就能跑10+个主流Benchmark，将原本跨夜的评测缩短到几十分钟。

参考资料：

<https://arxiv.org/abs/2611.03850>

编辑：LRST

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=859f995e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXhxjLvKV6cXYB0xYCuOdJ7FFVhrWZBk4icMI8l7p2Z02A9y1icg7hnyWbtVSh0Rn8MNks8zAwE8FMhicNTYWNTyZX8fhcD3QODz0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4d1d0395&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652745183%26idx%3D3%26sn%3Deaf3306d057eab82672904a997f934f7)
