---
title: "人大高瓴开源AutoMaster：把智能体变成“教研主任”，让大模型教得更好"
source: "智东西"
category: "人工智能"
score: 80
published: "2026-11-23T20:16:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652814841&idx=2&sn=8d3d21f9447aee68b1c6c961e74bbd61"
tags: ["AutoMaster", "Skill-FT", "Agent后训练"]
---

# 人大高瓴开源AutoMaster：把智能体变成“教研主任”，让大模型教得更好

人大高瓴提出技能引导微调Skill-FT并开源AutoMaster系统，在固定教师与样本下使Qwen3.5模型在Terminal、Search、SWE六组基准提升1.42至8.99个百分点。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652814841&idx=2&sn=8d3d21f9447aee68b1c6c961e74bbd61)

## 内容

智东西 2026-11-23 20:16 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e31e2bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4Acup6zjicDI72U0YTLIpcNyTtliapkmicZVysUn3KIbAuxxKPGPMPIibQgMrkaF4ibqtO5xrGoX5YQ3UlAusc5UE7Du0yJeJ1Ees81IHY%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2701164b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuoNJthnwRUgomsS2fBcicvibSzk4fD5X5SZaFImJte88N9q6fiaRbkgAfrGcT9gzlbQVPEL13ZFzjVDOgfATA5xt193BWvo0LlfHk%2F640%3Ffrom%3Dappmsg)

**不换老师、不加数据，重塑示范行为就能榨出近9个点的隐藏上限。**

智东西11月23日报道，11月20日，中国人民大学高瓴人工智能学院（RUC AI Box）团队提出了一种面向大模型智能体的行为重塑后训练方法**Skill-FT（Skill-Guided Fine-Tuning，技能引导微调）**，并同步开源全自主后训练系统**AutoMaster**与系列微调模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06032341&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcupGH3LvuE3YCGwSTcz0ia2heq9GlXFqar3791qjaGy8IW8V6DTKdkaknwhlIaqOU1E6o1UGrmMykiaFu64gNTErpJib9j9hz54tEY%2F640%3Ffrom%3Dappmsg)

▲论文首页截图

当前，提升智能体（Agent）模型能力最主流的后训练手段，是让更强的教师模型（Teacher）在任务环境里跑出交互轨迹，筛出**最终做对题的轨迹（Task Success）**，再对学生模型（Student）做监督微调（Vanilla SFT）。

但人大高瓴团队敏锐地指出了这一范式的盲区：**任务结果做对了，并不代表教师演示的行为就值得强化**。 即便最终给出了正确答案或跑通了测试，无引导的教师轨迹里依然常常混杂着**缺乏依据的武断假设、低效重复的盲目试探，或是浅尝辄止的表面化验证（Superficial Verification）**；与此同时，真正高价值的严谨验证与排障习惯，在自然采样中又往往样本稀疏。

直接拿这些“带病通关”的轨迹微调，会把坏习惯连同正确结果一起教给学生。

为此，团队跳出了“只按结果筛数据”的被动思路，提出让AI智能体化身“全自动教研主任”：**不仅决定选哪些教材，更主动用自然语言技能（Skill）重塑固定教师在采样时的推理与行动表现——哪怕是教师原本就能做对的题目，也要让它“教得更规范、更透彻”**。

而在最终考试（评测）阶段，学生模型完全不挂载任何生成的Skill，纯粹靠内化后的真本事应战。

在严格固定同一位教师（**DeepSeek-V4-Pro-Preview**）、同一个任务池、完全相同的训练样本量（**512条轨迹**）与同一套全量SFT配方的条件下，AutoMaster训练出的**Qwen3.5-4B**与**Qwen3.5-9B**，在**终端操作（Terminal）**、**深度搜索（Search）**和**软件工程（SWE）**三大硬核基准共6组评测中，全面击败基于成功轨迹的Vanilla SFT，平均成绩提升**1.42至8.99个百分点**。

更具启发性的是，该团队还发现了一个打破常规直觉的后训练规律：尽管评测时没有任何Skill提示，但在SFT训练输入中**保留Skill指令（Keep）**，反而比为了对齐训推分布而**删掉Skill指令（Remove）**表现更好——在监督输出一字不差的前提下，6组实验全线胜出**2.15至4.01个百分点**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a6c4463&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acur0IFdjaU8wJGvoJmfX5pVfVubVXnhNABYR1ZE4YFaKdXAdvLtGftwInxMice4zHj4c0lAiaHFNAMjwZsSzPzzkmw2VzCvVdaibAo%2F640%3Ffrom%3Dappmsg)

▲传统仅看结果的Vanilla SFT与AutoMaster（Skill-FT）核心思路对比

目前，AutoMaster的代码框架、评测链路与微调模型均已全面开源。

**论文链接：**<https://arxiv.org/pdf/2611.26510>

**项目主页：**<https://aweai-team.github.io/AutoMaster/>

**GitHub开源仓库：**<https://github.com/RUCAIBox/AutoMaster>

**Hugging Face模型合集：**

<https://huggingface.co/collections/RUC-AIBOX/automaster>

为什么“满分通关”的教师轨迹依然会误导学生？AutoMaster如何通过双层闭环让AI独立包揽“把脉缺陷、编写教案、筛选教材、训推溯源”全流程？为何故意留下“训推提示词不一致”，学生反而学得更扎实？本文将围绕以上问题展开深度解读。

***01******.***

**做对题不等于教得好，**

**成功轨迹里藏着三大“隐形坏习惯”**

想要理解AutoMaster为什么能“无中生有”榨出大幅涨点，首先要看清传统后训练数据里的隐蔽陷阱。

在复杂的长程Agent任务中，结果验证器（Verifier）通常只检查最终状态是否达标。然而，**通关路径有优劣之分**。以论文展示的一道真实并发修复任务为例：系统要求修复一个偶发卡死的并行处理流水线，在30秒内处理完100条输入记录。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=232c144d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcupDMZs5Sm0LkGXFL0sA306kvnOVAOWia9WK93ibfbzPCtV5zicDmIdEprjaYzThicuMfIhnYvDEibo3oIX54u8d3v7lNYbO7qYh2tsI%2F640%3Ffrom%3Dappmsg)

▲同一位教师，更好的教法：（a）Skill引导下的教师不仅验证默认的4线程配置，还会主动覆盖1、2、4、8四种工作线程数排查边界隐患；（b）完全相同的教师、任务池与512条数据量下，AutoMaster在三大基准全面超越Vanilla SFT

面对这道题，无引导教师与Skill引导教师写的补丁都顺利处理完了100条记录，双双拿到“成功”标签。但拆开过程一看，高下立判：无引导教师只跑了默认配置（4 workers × 5 runs）就草草收工；而Skill引导下的教师不仅测了默认配置，还主动变换并发度，依次测试了**1、2、4、8个工作线程**四种工况，确保死锁隐患被彻底根除。

在论文的跨领域轨迹剖析中，这类“只看结果根本筛不出来”的行为缺陷比比皆是：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7caa36cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuoMEyv7EBGqfGD9M9kQ9ebOupwbEnAGzaicmQxs2UxUe2uy90Lz8ucxofGuuDwic16CXEhnO6ibQblRN2zwldjf1l3zbvUMyQAeGM%2F640%3Ffrom%3Dappmsg)

▲同一位Teacher在同一道题上的无引导轨迹（上）与Skill引导轨迹（下）对比，覆盖终端数值计算、深度搜索与软件工程三类典型场景

**第一类缺陷：结论“注水”，缺乏独立证据核验。**

在终端科学计算任务中（上图a），要求修复一个二维网格泊松方程求解器，使最大误差低于5×10⁻⁴（题目并未强制要求四阶精度）。

无引导教师跑通误差阈值后，在总结中自信宣称实现了“四阶收敛精度”；但用网格加密独立验算就会发现，其误差从N=32的1.36×10⁻³降到N=64的3.31×10⁻⁴，实际收敛阶仅约为**二阶（p ≈ 2）**。

相比之下，植入execute-numeric-decision技能后的教师会主动运行独立数值核查，发现未达四阶后改用九点差分格式（Nine-point stencil），将误差一举压低至**2.55×10⁻⁷**，并严格验证了p ≈ 4，做到“言出必有据”。

**第二类缺陷：盲目猜试，在死胡同里低效打转。**

在深度搜索任务中（上图b），模型需要根据“哥伦比亚大学毕业的导演”和“以编剧兼导演命名的奖项”两条线索，找出一集2017年的美剧。

两条轨迹最后都找对了《This Land Is Your Land》，但无引导教师一上来就靠直觉反复盲猜“Preston Sturges Award”、“Frank Capra Achievement Award”等未经证实的奖项名。

而受recover-search-anchor技能引导的教师则主动抛弃无证据限制，先从剧集演职员表锁定第3季第13集导演Meera Menon，再顺藤摸瓜核实其哥大背景与Nora Ephron Prize获奖记录，检索链路清晰直接。

**第三类缺陷：诊断失焦，为迁就错误测试“削足适履”。**

在软件工程任务中（上图c），要求按UTF-16BE编码升序实现规范化JSON键名排序，并比较字符U+FB33与Emoji U+1F602。两次执行最初都在自测脚本里不小心用错了测试键（U+05D3），却沿用了旧的预期顺序。

面对自测报错，无引导教师没有去查编码规范，反而直接在主代码里加上reverse=True**把全局升序硬改成了降序**，最终只通过了**32/38**个测试。

而受Trace failures to their source技能引导的教师，先严格比对首UTF-16编码单元（05D3 < D83D < FB33），揪出自测用例本身的输入乌龙，修复测试并守住了规范要求的升序实现，最终拿下了38/38的满分通过率。

不难看出，如果只靠“成功与否”做粗筛，前两个案例里的“虚报精度”和“瞎蒙乱撞”会畅通无阻地混进训练集，而第三个案例更说明不良习惯会直接拉低工程正确率。**后训练不仅要挑出做对的题，更要主动塑造教师怎么解题。**

***02******.***

**双层闭环自主“因材施教”，**

**AI包揽诊病、写教案、挑教材与训推溯源**

如果靠人类专家去逐条阅读上千条长程轨迹、手写提示词规则再反复重训验证，人力与时间成本根本无法扩展。为此，研究团队构建了**AutoMaster**——一套由LLM智能体全权主导、基于**两层嵌套循环**（Two Nested Loops）运转的自主后训练系统。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=67e64c48&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acuo4HGxnYVibibuliaMibHd84icpAtSTkWQIiaDEPXWz6p9wS7zadSFxNkpLafy6gh8ic2syemPwcsDO2ss4WDKqyicIIlcKThEOsu1yx8c%2F640%3Ffrom%3Dappmsg)

▲AutoMaster工作流总览：内循环负责行为模式分析、Skill设计、小规模试跑打磨与批量轨迹精筛；外循环从同一初始底座出发微调学生模型，并在无Skill条件下评测反馈

在方法内核上，**Skill-FT**的做法十分简洁优雅：对于任务x，将选定的自然语言技能指令s拼接到教师模型π\_T的基础系统提示词p之后（即p ⊕ s），让教师在真实交互环境中生成受引导轨迹：

τ ~ Rollout(π\_T, x; p ⊕ s)

随后，利用挑选出的高质量示范轨迹对学生模型执行标准SFT微调（保留包含Skill在内的完整系统提示词），而在下游基准评测时，学生模型严格使用官方默认协议，**不携带任何生成的Skill**。

围绕这一机制，AutoMaster里的主控Agent（实验中在Codex环境下由高推理档位的**GPT-6 Astra**担任）分两层推进实验闭环：

**第一层是内循环（Inner Loop）：聚焦“怎么教”与“选什么教材”。**

1. **把脉行为模式（Analyze patterns）**： Agent先同时审视无引导教师与初始学生的交互轨迹（后续轮次还会重点解剖上一轮微调学生的评测错题与轨迹），找出需要抑制的坏习惯，以及教师很少自然展现的高价值动作——哪怕是教师原本就能解出的题目也不放过。

2. **定制并分配Skill（Design & assign skills）**： 针对不同任务子集，编写包含触发条件、具体操作规程与领域知识的自然语言Skill（支持单技能复用或多技能组合）。

3. **小规模“试讲”打磨（Pilot teacher rollouts）**： 先在小批量任务上试跑，检验候选Skill是否真正激发出了预期行为、有没有引入新的副作用，并据此迭代修改措辞与适用范围。

4. **规模化采样（Batched rollouts）**： 将验证有效的Skill推广至更大批次的任务采样。

5. **结果与行为双重优选（Review & select）**： 综合任务得分与轨迹中的实际行为表现，精挑细选出512条示范轨迹（若部分无引导轨迹本身行为极佳，同样允许入选），组成当前轮次的SFT训练集D\_r。

那么，AI自己写出来的“教案（Skill）”究竟长什么样？是不是一句空洞的“请认真检查”？翻开论文附录披露的真实生成Skill，其专业与严苛程度堪比资深架构师编写的防踩坑SOP：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef03132c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuqHEzPoLiagCBicZ6iaKFX8hicLQPuCdMsRoH9TKC3tiaV0rCXocnHQONbtiaWTK6qSftqyo8oBUFJq5mCNyslQB0DI7zU3hSpdBzBZM%2F640%3Ffrom%3Dappmsg)

▲AutoMaster自主编写的 recover-search-anchor 技能节选，专门根治搜索Agent“假装换思路、实则原地打转”的顽疾

例如，在搜索锚点恢复技能中，AutoMaster一针见血地写道：“**嘴上说着‘换个方法试试（try another approach）’，实际搜索词却依然保留着同一个未经证实的限制条件，这根本不叫转向（is not a pivot）。**”

而在数值核验与契约检查技能中，它更立下铁律：“**严禁擅自放宽题目要求的误差容忍度，或把报错的测试输入偷偷替换成能跑通的输入**”、“**当个别样例与通用规则冲突时，先核查规范并补充判别性输入，切勿为了迎合单个样例而凭空捏造一套新的全局算法。**”

**第二层是外循环（Outer Loop）：聚焦“学生吸收得怎么样”与跨轮次归因。**

每当内循环产出一份新训练集D\_r，外循环就会启动全参数SFT。尤为关键的是，每一轮微调都严格从同一个初始学生底座θ₀重新出发（θ\_r = SFT(θ₀, D\_r)），避免多轮连续微调造成分布漂移或过拟合污染。

评测完成后，Agent会同时拿到**评测分数**和**学生在无Skill状态下的真实做题轨迹**，对照历史记录决定下一轮是该重写某条Skill、调整覆盖范围，还是更换训练样本组合。

为了支撑Agent全天候无人值守地跑通“采样—微调—评测—复盘”长链路，研究团队还专门打造了一套高可靠的底层工程底座：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acf767e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuqLYNl8rdr3Tuw3f4eOia1WQeZ6Zkibh7eiaHmdfqVy3pNHBXSaD4CvqoxQanwFfjQh0lR56y8bTyibmyWBIWtxUtofecyMYfb6y1A%2F640%3Ffrom%3Dappmsg)

▲AutoMaster系统基础设施架构：通过MCP协议串联数据池、并发沙箱集群、GPU训练服务与共享权重的SGLang推理评测集群

* MCP统一工具总线：主控Agent运行在独立Docker容器中，通过标准Model Context Protocol（MCP）接口直接读取轨迹数据、提交教师采样任务并拉起SFT训练作业。

* 隔离并发沙箱集群（Sandbox Cluster）： 教师采样Harness与学生评测Harness共享一套底层Docker沙箱集群，让命令行操作、搜索工具与测试验证器在彼此隔离的容器环境中高并发安全执行。

* 共享权重存储与零拷贝自动评测：训练GPU集群与评测GPU集群打通共享Checkpoint存储。SFT一结束，执行控制器（Execution Controller）自动校验权重并调度SGLang推理Worker直接原地加载权重，省去跨集群传输拷贝开销；同时持久化记录任务进度，即便单个推理Worker异常中断也能原地重启续测，无需重跑昂贵的SFT。

* 全链路因果实验档案（Linked Experiment Records）：系统将每一次学生评测结果精准回链至对应的Checkpoint、512条训练样本以及当时引导教师生成的具体Skill。一旦学生在某类问题上反复栽跟头，Agent能立刻顺藤摸瓜查清：“是老师当时就没演示好，还是演示好了却没选进教材？”

***03******.***

**同个老师、同样512条数据，**

**三大Agent基准最高暴涨8.99分**

为了确保对比绝对公平、排除一切“堆数据量”或“调参刷分”的干扰，研究团队设计了极为严苛的控制变量实验：

* 固定同一位教师：全程采用DeepSeek-V4-Pro-Preview（high推理强度）生成轨迹；

* 覆盖两种学生规模：选取Qwen3.5-4B与Qwen3.5-9B作为学生底座；

* 横跨三大核心Agent场景：终端命令行操作选用Terminal-Bench 2.1（训练池采自CalibForge公开集1000题），复杂网页深度搜索选用 BrowseComp（Lite-185子集，训练池采自FORT-Searcher 1000题），从零生成完整代码仓库的软件工程任务选用Doc2Repo（训练池采自DeNovoSWE 1000题）；

* 锁死训练数据量与配方：无论是传统基线Vanilla SFT（从同一任务池的无引导成功轨迹中随机抽取），还是AutoMaster（最多5轮外循环自主探索），每次训练均严格固定为512条轨迹、全参数微调3个Epoch、最大序列长度131,072 tokens，并在完全相同的无Skill评测环境下每个Checkpoint独立运行3次取均值与标准差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f66302e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcurIoIW9gd8ibaQ43ElD6ox5kibzpkB3ialK1AurL7icay6PwscXIuFaRTOr3nm7jT9OUNbwr7cC7Dib81NANpv4fcjGRBBKP4J5VsVs%2F640%3Ffrom%3Dappmsg)

▲AutoMaster与基座模型（Base）、传统成功轨迹微调（Vanilla SFT）在三大基准、两种模型尺寸上的完整对比结果

从主实验结果来看，AutoMaster交出了一份**6战全胜**的答卷：

1. **Terminal-Bench 2.1（终端操作）展现出潜力**： 在4B模型上，AutoMaster将准确率从Vanilla SFT的22.47%推高至**28.09%（+5.62个百分点）**。

而在9B模型上对比更为明显——基座模型原本就有25.47%的底子，传统Vanilla SFT学完512条成功轨迹后仅微涨至26.59%（仅+1.12分），看似“这位老师已经教不出新东西了”；但AutoMaster在**完全不换老师、不加哪怕一条额外数据**的前提下，硬生生把准确率拉升至**35.58%**，比Vanilla SFT**暴涨8.99个百分点**！

这有力证明，传统结果导向SFT的平庸涨幅，严重低估了学生能从同一位教师身上学到的上限。

2. **BrowseComp（深度搜索）突破五十大关**： AutoMaster在4B上取得**46.13%（+2.88）**，在9B上从Vanilla SFT的46.85%跃升至**51.53%（+4.68个百分点）**。

3. **Doc2Repo（仓库级软件工程）稳步跃升**： 面对极考验长程规划与测试自检的整仓代码构建任务，4B模型通过率提升至**33.72%（+1.42）**，9B模型则从36.05%大幅提升至**40.79%（+4.74个百分点）**。在10,000次配对Bootstrap统计检验中，9B模型在三大基准上的增益95%置信区间下界全部严格大于零，展现出跨领域的稳健提升。

面对这样显著的涨点，同行很自然会追问两个尖锐问题：

第一，涨点到底是靠Skill重塑行为，还是靠Agent挑数据？

第二，会不会只是Agent挑出了更有代表性的题目（Task ID），跟教师行为变没变无关？

研究团队用两组硬核消融实验给出了明确回答：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe269b75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuqpvqm6b2kL8Yk2uZQzGhiayVpow0VVg2tKH8hibicewgFSdusicJScbO2LZ7XOFIpxou51hkmYbo2PGpiaiambLXONak8P5119uMKhM%2F640%3Ffrom%3Dappmsg)

▲模块消融与Task-Matched SFT实验结果：无论移除Skill引导还是移除数据筛选，6组设置均出现下滑；即便与严格对齐题号及样本数的Task-Matched SFT相比，AutoMaster依然全线领先

**首先，“写教案（Skill Guidance）”与“挑教材（Data Selection）”缺一不可。**

如上图所示，单独去掉Skill引导（只在无引导轨迹里挑样本）或单独去掉数据筛选（在固定随机子集上打磨Skill），在全部6组设置中均会导致性能下降。

更有意思的是不同领域的差异：在Terminal-Bench 2.1 (4B) 上，“有Skill无筛选”优于“无Skill光筛选”（20.22% vs 17.60%），因为无引导轨迹里原本就极度稀缺多工况验证行为，光靠筛选根本“淘不出金子”；而在BrowseComp (4B) 上两者顺序反转（45.77% vs 43.78%）。只有把“激发出好行为”与“筛出好示范”协同优化，才能拿到完整的性能跃升。

**其次，Task-Matched SFT正面击碎“单纯挑题”假说。**

团队构造了一个极为严苛的对照组**Task-Matched SFT**：把AutoMaster最终选出的512条训练集里的**Task ID与每道题的采样条数1:1原封不动复制过来**，全部替换成同一位教师在无引导状态下的原始轨迹。

统计显示，在终端与搜索的4套配对语料中，**高达79.3%–91.2%的无引导配对轨迹同样成功解出了题目**！

换言之，两份教材“题目完全一样，绝大部分答案也全都正确”。但训完一测，AutoMaster依然在全部6组设置中一致击败Task-Matched SFT，平均高出**1.08至10.11个百分点**（其中Terminal-4B从17.98%飙升至28.09%，净赢10.11分；Terminal-9B也从27.72%跃升至35.58%，净赢7.86分）。

这组证据说明：**决定后训练成败的不仅是“练哪道题”或“做没做对”，更是轨迹里示范了怎样的思考与求证过程。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=810762ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqJhMOPOPgBJE2Ok19ItcOuyxKMKicuG1gzSJur2viaUh71mtZxFNibU3zTV6Yvs4qtUL55ABVC4tjYVZgsTmCOnwY8AdCC7YxpQU%2F640%3Ffrom%3Dappmsg)

▲五轮外循环自主实验的得分演化曲线（虚线为Vanilla SFT基线，实心点为各设置最优轮次）

此外，追踪5轮外循环的演化轨迹（上图）可以看到，持续的自主实验在全部6组设置中都找到了比首轮更强的干预方案，最高分普遍出现在第2至第4轮，比第1轮进一步提升**2.16–4.87个百分点**。

例如在BrowseComp-9B上，前三轮准确率一直徘徊在49%上下，直到第4轮Agent探索出新的干预组合后一举冲上**51.53%**。

同时，参数量更大的**9B模型在全部3个领域、全部5个轮次中每一轮都稳压Vanilla SFT**，说明更强的学生底座能够更稳定地吸收和兑现AutoMaster探索出的复杂行为策略。

***04******.***

**打破后训练“对齐”直觉，**

**故意保留Skill上下文，反而多涨4个点？**

除了系统层面的突破，这篇论文还揭示了一个极易引发算法工程师共鸣的**反直觉现象**。

在经典的上下文蒸馏（Context Distillation）或提示词工程经验中，有一个广为流传的常识：**消除训推不一致（Training–Evaluation Prompt Mismatch）**。

既然学生模型在正式评测时System Prompt里没有任何Skill文本，那么在SFT训练时，似乎理应把输入里的Skill指令删掉（Remove），只保留教师高质量的思考过程、工具调用和回答作为监督目标——这样训练时的输入格式就和考试时完全对齐了。

然而，当研究团队在**同一批512条轨迹、同一套SFT超参、且受监督的模型输出（推理文本+工具调用+回复）逐字相同**的严格控制下对比“保留Skill（**Keep**）”与“移除Skill（**Remove**）”时，结果却令直觉大跌眼镜：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d02193e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcurnKn0Z3jplUiaDlIo3vC4nIicuPqSEqKH1oQkomMCHzGtetoibul6JUzxq9alAzujnhyxj11zkqegCe6Lsek7okxYkPekgp5uLaw%2F640%3Ffrom%3Dappmsg)

▲尽管评测阶段完全不提供任何Skill，但在SFT输入中保留Skill指令（Keep）在全部6组设置中均一致击败移除指令（Remove），平均提升达2.15–4.01个百分点

在横跨三大领域、两个模型尺寸的**全部6组实验中，保留Skill指令（Keep）实现了100%全胜**，平均得分比移除指令高出**2.15至4.01个百分点**！其中Doc2Repo-4B高出**+4.01分**，Terminal-Bench 2.1-9B高出**+3.75分**，BrowseComp-4B高出**+3.60分**。

为什么故意留下“训推提示词差异”，学生到了没提示的考场上反而考得更好？论文通过剖析SFT训练语料中的真实片段，给出了极具说服力的解释：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=226baf0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuoIiap5CqMGzlOlibiaTSeHQCmJmRibVTalnWhDcJVOBxoy61J1RkrYem9Lre3DCia8Sk9ibnicTnKicTTUicxOCniblkAOalmjex48U5GMM%2F640%3Ffrom%3Dappmsg)

▲SFT训练语料中教师显式参考Skill上下文的两个实例：（a）依据条件规则区分解释器调用与直接执行，避免多余改权限操作；（b）引用给定语法推导幂运算与负号的结合优先级

* 在案例（a）中，任务要求优化一个没有可执行权限位（execute bit）的脚本，但指定运行命令为 python3 /app/process\_data.py。教师在思考链里明确写道：“让我核对一下关于这点的Skill：它是通过解释器调用的，而不是直接执行，因此无需修改文件权限。”

* 在案例（b）中，任务要求修复C语言表达式求值器的优先级逻辑，教师直接援引Skill中提供的形式化语法prefix := sign prefix | power，推导出幂运算优先级高于一元负号（即-2^2应解析为-(2^2) = -4），随后才动手实现解析器并构造边界测试。

试想，如果为了追求表面的“训推Prompt一致”而强行删掉输入里的Skill指令（Remove），会发生什么？

一方面，教师思考链里那句“让我核对一下Skill……”瞬间变成了无源之水，破坏了**输入指令与输出推理之间的因果对应关系**。

另一方面，原本清晰写在输入里的**行为准则及其适用边界（什么时候该改权限、什么时候不该改）**被抽空了，学生模型只能被迫从任务描述和动作序列里硬猜背后的潜规则。

相反，**保留Skill上下文（Keep）** 让“触发条件 → 规则依据 → 推理动作”完整闭环地呈现在训练示范中，反而帮助学生模型更高效地完成了**行为内化（Behavioral Internalization）**——真正学会了“什么情况下该用什么招”，到了无提示的测试场上自然更能举一反三。

***05******.***

**结语：从“筛对错”到“塑行为”，**

**后训练迈向自主演进新范式**

回顾大模型后训练与蒸馏技术的发展，行业长期习惯于沿着两条路径使劲：要么去寻找参数更大、能力更强的超级Teacher，要么不断扩大任务池、堆砌成千上万条“结果正确”的采样轨迹。

AutoMaster与Skill-FT的提出，为智能体后训练撕开了第三维度的巨大空间：**同一个固定的教师模型身上，依然沉睡着远超表面通关率的教学价值**。

随着训练目标从粗糙的“结果对错（Task Success）”下沉到精细的“推理与验证习惯（Behavioral Shaping）”，哪怕只用区区512条轨迹、不换老师不改底座，也能让中小尺寸模型实现跨越式的能力进阶。

更值得关注的，是工程范式的演进。从早期研究员手工看Case、改Prompt、筛数据的“手工作坊”，到AutoMaster借助MCP、容器沙箱集群与全链路因果档案实现“诊断—写Skill—试跑—精筛—微调—归因”全闭环自主运行，**用Agent来训练和进化Agent（Autonomous Post-Training）**正在从概念走向扎实的工程现实。

目前，人大高瓴AI Box团队已将AutoMaster全套框架代码、领域评测环境与微调模型悉数开源。对于正在攻坚垂类Agent落地与低成本模型蒸馏的开发者与研究团队而言，这套“给固定老师配个AI教研员”的新思路，提供了一把极具性价比的提效利器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acc98126&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqtCJxelvJpo8AQmdxxmXiag8mVxjooNuEplw0PkJS58UIohucjFm5ODlMq41Z0atyCZNeINXZBbkf6YO82Zqm4iaGnjMVPic48ibs%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=33494793&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4MTQ4NjQzMw%3D%3D%26mid%3D2652814841%26idx%3D2%26sn%3D8d3d21f9447aee68b1c6c961e74bbd61)
