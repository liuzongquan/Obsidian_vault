---
title: "如何用国产芯片做出大参数前沿模型？深度拆解 MiniMax-M4 技术报告"
source: "CSDN"
category: "技术工程"
score: 83
published: "2026-12-04T18:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839538&idx=1&sn=a2d1ea5acd3804d8a851a77294bfc2c1"
tags: ["MiniMax-M4", "2.74T参数", "昇腾950DT"]
---

# 如何用国产芯片做出大参数前沿模型？深度拆解 MiniMax-M4 技术报告

CSDN拆解MiniMax-M4的78页技术报告：2.74T总参数、66B激活、1M上下文，并给出国产芯片上的解码吞吐对比。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839538&idx=1&sn=a2d1ea5acd3804d8a851a77294bfc2c1)

## 内容

CSDN 2026-12-04 18:42 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=428fd389&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEyiaOVYDkYT3jPDnQ0ZKLwVFRE4Gj4ibBYicBZicTdYHhlPM9v14dSKLlLVw2h3jHehoicOEugZSUsL4Hwyn2tjS0LqYDnsLLf17W8o%2F0%3Fwx_fmt%3Djpeg)

当外部高端算力与显存规格双双受限，国产大模型已很难继续靠单纯堆卡支撑大规模训练与部署，竞争重心正转向模型架构与系统工程对每一单位算力和每一字节显存的压榨效率。

作者 | 高淼森       

出品 | CSDN（ID：CSDNnews）

12月3日深夜，MiniMax发布并宣布将在几周后开源新一代原生多模态混合专家大模型MiniMax-M4（下称M4），并同步公开78页技术报告《MiniMax-M4: Scaling Model Intelligence Under Compute Constraints》。

报告披露，M4总参数量达2.74T，单token激活参数66B，原生支持1M上下文窗口。在高端GPU与高带宽内存（HBM）供应受限的背景下，这份报告重点展示了M4在华为昇腾950DT、阿里平头哥真武M890等国产算力芯片及异构集群上的全栈软硬协同方案。

以华为昇腾950DT对比英伟达旗舰GB300：前者HBM容量（144GB对比288GB）与带宽（4 TB/s对比8 TB/s）均为后者的一半，FP8峰值算力（1 PF对比5 PF）为20%，FP4峰值算力（2 PF对比15 PF）仅有13%。

但在单用户生成速度达到每秒100 token的延迟约束下，2.74T的M4在昇腾950DT上跑出了单芯每秒1,589 token的解码吞吐量，追平跑在GB300上的1.6T模型DeepSeek-V4-Pro，达到同量级2.8T模型Kimi K3.1在GB300上解码吞吐的约4倍，并高于对比榜单中的全部GB200基线。与此同时，M4在30项主流基准评测中拿下27项开源最优成绩（SOTA）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4514bc2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEy3ibwrQ5n59iapzHLbUECwFXUpCHzwjwHM8fBhqBgLHsYn41Ee9tBTNELmbDMgvGulk2xlsYA1LAUmcHO6FGKslVAspDfWIGU0A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当外部高端算力与显存规格双双受限，国产大模型已很难继续靠单纯堆卡支撑大规模训练与部署，竞争重心正转向模型架构与系统工程对每一单位算力和每一字节显存的压榨效率。在这份78页的报告里，MiniMax从存储卸载、国产超节点算子重构与异构集群强化学习三个层面，交出了M4的工程解法。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

**模型与存储协同：百万级上下文卸载至固态硬盘，扩容而不降速**

进入Agent时代，几十万乃至百万级上下文与近3T模型权重叠加，会让原本减半的HBM容量进一步见底。面对这一约束，M4没有选择缩减模型参数，而是在注意力结构设计阶段就把存储粒度精确对齐到固态硬盘物理页，核心落在自研稀疏注意力MSA2（MiniMax Sparse Attention 2）与异步存储引擎MFlashKV的协同设计上。

在主分支中，MSA2采用共享KV的多查询注意力机制，让128个查询头共享单一键值头（单头维度256）。这一设计直接把单token的KV缓存占用压低至初代MSA的四分之一，不仅大幅提高了算子计算密度，也显著削减了反向传播时的显存同步开销。同时，MSA2仅对256维中的前64维施加旋转位置编码（RoPE），Value向量则直接截取未经旋转的后192维，既保住了256维Key的完整表达力，又避开了低精度下逆向旋转造成的不可逆舍入误差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=831254bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjExfX8cQZibiblNKicS51bKMlXLgsgLFianBaBkEhMxXkr9JbibLYTlH6ricsVC6Cl8PhTLKPeIO75aRWWTs3fT9gL5tMtu3MY17CxOiag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在稀疏粒度上，MSA2将历史上下文切分为连续的16-token块，每次计算仅从最长1M文本中挑出128个块、共计2,048个token。在256维与8-bit缓存精度下，单个16-token块恰好占满一个4 KiB的SSD物理页。这一尺寸比初代128-token大块精细8倍，也从底层消除了读取外存时的读放大。

为抑制索引分支自身的计算增长，MSA2配置了16个索引查询头与单一索引键头，并通过学习向量将连续4个索引键压缩为1个代表键，使索引计算量与缓存体积同步缩减4倍。在此之上，M4引入了2层前瞻索引机制：从网络第2层起，第n层所需的稀疏块索引提前在第n-2层注意力之后、MoE模块之前便启动计算。微基准测试显示，仅看稀疏注意力核心算子本身，MSA2相比初代MSA在BF16前向、BF16反向、FP8 Prefill和FP8 Decode上分别取得3.98倍、1.54倍、4.48倍和8倍的吞吐提升。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fb9ebd1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyZkvjqvX17TTkUf9gwU1ricPXquRZSZhz5V1PU5WksTujU0SJNqLa37hENeY4D8b5vZT4icsgwkUtcE2Z0mtBOcezfkAK49VGLg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

2层前瞻打开了跨越两个MoE块与一个注意力块的时间窗口，MFlashKV正是嵌在这个窗口里完成存储卸载。它将完整冷历史存放在本地或远端SSD中，HBM内仅常驻压缩索引、锚点块、局部块与高频命中块。依托GPU驱动的异步I/O引擎，提交内核在确定缺页块编号后直接发起4 KiB对齐读请求并退出，全程无需CPU逐笔介入或常驻轮询；待目标层启动前，再由完成内核校验数据就绪状态。磁盘访问时延由此被掩盖在前面层的矩阵运算之下，实现不强依赖海量HBM的百万上下文实时推理。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=87b30695&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEw1UhNm4aRNW1hGoGLzpp5gFpWibzUeYjbDe864ySVNZEEj5ia5lianj2ooVlbKe7CdJJYbT7C2bBkO1zIiaZGqyV3x4SfGuyasQMg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

国产超节点重构与异构RL扩展：单芯跑出1,589 tps，撑起大规模后训练

压低显存门槛之后，要在FP8与FP4峰值算力分别只有旗舰GPU 20%与13%的国产芯片上追平GB300同行，靠的是紧贴国产超节点互联特征与硬件功耗边界的算子重构。

在阿里平头哥真武M890与华为昇腾950DT超节点上，卡间互联带宽极高且计算与访存配比紧凑，MiniMax围绕推理关键路径落地了三项内核级优化：

1. 投机式在线Softmax：索引器返回的TopK块按得分降序排列，最先遍历的头部块大概率已锁定全局最大值。内核据此跳过常规的逐块归约与输出重缩放（仅在异常时回退精确更新），使MSA2算子提速约10%。
2. 2层前瞻索引器独立布卡：在卡间通信极快的国产超节点上，索引计算反而容易从后台掩盖项变成主干上的串行卡点。团队将其拆至独立芯片组并行执行，仅以不到2%的吞吐代价换回约10%的端到端时延下降。
3. 张量并行计算与通信融合：将归一化、位置编码、FP8量化与KV写入直接融合进QK矩阵乘，并将跨卡归约通信融进输出矩阵乘，砍掉中间张量往返HBM的读写开销，再降约8%时延。

面向非超节点高并发部署时，M4每层包含384个路由专家与1个共享专家，专家权重访存重，而稀疏注意力更偏爱小微批次。系统引入注意力与前馈网络分离（AFD）架构，将多组小批次注意力节点汇聚至固定EP16专家组，配合跨微批次共享专家融合及流量减半的INT8通信量化，在提升前馈网络利用率的同时避开了过早撞上通信墙的瓶颈。

随着流水线空泡被逐一抹平，持续Prefill阶段开始先于理论算力峰值触及芯片的“功耗墙”。由于动态功耗随频率急剧攀升，前序算力密集的投影层一旦触发硬件降频保护，会连带拖累下游的MSA2与MoE算子。团队没有一味追求单算子极速，而是通过分块排序与数据重排压低注意力输出投影的单次操作能耗，为下游算子让出频率余量，最终让多层Prefill时延再降近6%，其中过半提速来自下游未改动算子的主频回升。面向极致低时延的小批次交互，系统还配套了Fast MegaEngine，以8路张量并行将68层编译为持久核链并配1张专用索引卡，去除主机端同步等待，协同5层稠密DSpark草稿模型完成投机解码。

用国产算力跑通高吞吐推理之后，最吃算力的强化学习（RL）采样得以铺在含国产芯片的异构集群上持续扩容，从而打破“高端卡受限即无从迭代下一代模型”的死局。

这套底座从预训练阶段便已对齐部署规格。前4层稠密、后64层MoE，共68层的M4主干与631M参数的MiniMax ViT从头联合训练，实现图像4倍、视频8倍时空压缩，并以分模态路由均衡避免视觉块挤爆热门专家。同时，模型从1M长上下文阶段起便开启贯穿SFT与RL的量化感知训练，使训练、采样与推理运行在统一精度下。

算力账本上，M4的三阶段中期训练与后训练RL分别仅占预训练算力预算的20%与21%，但综合基准曲线仍呈非饱和上升。任务供给由自动化系统MSynth挖掘生成标准化任务，并经上下文隔离的精炼回路Mill剔除漏判与刷分漏洞。

具体到强化学习，团队采取了“先横向扩出、再纵向收拢”的两步走策略。

第一步是横向扩出（Scale-Out）。团队没有把五花八门的任务硬塞进同一个训练池里互相干扰，而是调动包含国产芯片在内的多套异构集群，针对代码、桌面操作、设计与3D、科学、安全、金融等7大以上领域，并行训出了28个垂直专家模型。训练中同时引入了长度和轮次惩罚，让模型在5档推理力度下，只用约80%的输出token就拿到了更高的通过率。

第二步是纵向收拢（Scale-In）。28个专家训完后，通过多教师在线策略蒸馏（MOPD）合并进同一个统一模型。为了避免一上来就跑超长轨迹白烧算力，团队先从较短的推理前缀学起，再分阶段放开长度，最终只用不到全长训练40%的算力，就让合并后的模型追平甚至微超了单个专家的上限。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a0259dc5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyA4l8naKq7M3ibMLC8VPy8eNJ1DmZEarpcmWFd6dubbvvGArq2KXjtO9kTRj1ye3k81t52yRAuDpdhWmzfV1YYrhrpRwf8BrVA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

要让2.74T的大模型在几十个专家轨道间顺畅流转，背后靠的是自研后训练基建Forge和执行层AFlow的配合。AFlow通过标准接口直接接入Claude Code、Codex、OpenCode、MiniMax Code等外部工具链，并实时预测任务返回节奏，让Forge能在5到10秒内动态切换集群的预填充与解码角色，使有效采样吞吐比固定配比高出51%。

而在多专家联合打分环节，系统利用各专家源自同一基座的特点，只在缓存池里存压缩后的权重差值，把近3T模型的专家切换延迟压进了10秒以内；叠加动态专家负载均衡，又额外换回约15%的训练效率与18%的解码吞吐提升。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

性能和成本可兼得：30项评测拿下27项开源SOTA

在受限国产算力上部署2.74T模型并保持高吞吐，前提是智能水平与综合成本同时站得住脚。从报告公布的30项跨领域标准评测来看，M4守住了开源第一梯队的智能上限，也并未回避与海外最顶尖闭源模型的现实差距。

在与Kimi K3.1 Pro、DeepSeek-V4.1-Flash-1017及GLM-5.3的开源模型对比中，M4在30项测试中斩获27项第一，覆盖智能体编码（10/11）、科研与系统工程（5/6）、通用智能体（3/4）、芯片工程（2/2）与金融商业（7/7）。具体而言，M4在FrontierCode-AA 2.0拿到33.0分，SWE-Marathon v1.2达到44.0分，ProgramBench取得40.0分，分别领先次席开源模型4.8、4.8和8.5分；科研与系统基准FrontierCS 2（46.6）与RSI-Infra Bench（22.5）领先第二名开源模型12.6与8.3分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0ad7b57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwlVAgDVFgE4oDF1pOrRH1VyZZOAvKhYH4MDfCIU64v2nLnrF5A72vnK2SyJBgEzGeO5d8gAKiadakjYRMHwEibcTUu02td3ssWY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对标海外闭源前沿模型（Claude Fable 5.2、Claude Opus 5.5、GPT-6.2 Sol、Gemini 4 Neon），M4也在多个垂直场景追平或实现局部反超：Frontier Finance取得64.1分，高于Opus 5.5（57.2）与GPT-6.2 Sol（47.0）；DesignArena（HTML）拿到1440.0分，逼近Opus 5.5（1445.0）且高于Gemini 4 Neon（1437.0）；Finance Agent v2（66.7）超出GPT-6.2 Sol（58.9），YC-Bench净值290万美元追平Opus 5.5；OSWorld v2.1拿到80.0分贴近Opus 5.5的81.8分，芯片工程基准Razavi-Bench取得94.3分，高于GPT-6.2 Sol（92.7）。

性能与计算成本之间的平衡，进一步通过可调推理档位与系统减负落地。M4支持Low到Max五档推理力度调节，在内部编码集Code++、OSWorld v2.1与Frontier Finance三项测试中，从最低档升至最高档分别以1.5倍、1.9倍和5.7倍输出token，换取了18.3、10.6与7.4分的单调提分。结合SSD分担HBM降低了硬件门槛、单芯1,589 tps抬高了并发密度，以及RL长度轮次惩罚压掉约20%冗余token，M4在不牺牲性能的前提下，把算力与token消耗控制在了可规模化范围内。

报告在结尾同样明确列出了现存差距：在极长程软件工程任务如FrontierCode-AA 2.0与SWE-Marathon v1.2上，M4距离海外最顶尖闭源模型仍有真实距离，推理力度与复杂任务的按需匹配也仍有优化空间。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

一条不靠单卡堆料跑通的新路径

芯片供应与HBM容量限制没有封死中国大模型的进步空间，反而把工程实践推向了稀疏注意力页对齐、SSD存储卸载、功耗墙算子重构与跨异构集群强化学习的系统工程深水区。

MiniMax-M4在华为昇腾950DT与阿里平头哥真武M890上的实测证明，硬件约束并非无解，只要模型架构与底层系统足够贴近硬件物理特性，近3T规模的大模型同样能在国产算力上跑出高吞吐、低时延与第一梯队的智能表现。

落到产业与商业层面，在M4开源2.74T权重及整套高效部署与训练方法后，改变的不只是榜单排位。它将把超大规模模型的推理效率拉到可规模化落地的区间，既为国内算力生态提供经过生产级验证的模型样板，也让金融、芯片、生物医药与科研等高度依赖专业知识的行业，第一次拥有能够基于自有数据持续开展大规模后训练与RL定制的高上限基座。

拉长周期来看，更关键的信号在于后续迭代的可持续性。当国产算力具备大规模扩展的条件，M4仅用预训练21%的算力便跑出了尚未饱和的强化学习曲线后，外部算力与存储限制也就很难再锁死下一代模型的演进节奏。不靠单卡堆料，而是靠底层架构与系统工程把算力差距持续缩小，这条新路径正在变得越来越清晰。

技术报告与项目主页：<https://github.com/MiniMax-AI/MiniMax-M4>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c0e3d06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujJIy4Pr5C99icC8X4yWM0KdBJGNjIoTuEAHjXmjto5Z95F6TrT5rlpwauyNsmKdnLHHayQsibI21Nw%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=044b9f77&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839538%26idx%3D1%26sn%3Da2d1ea5acd3804d8a851a77294bfc2c1)
