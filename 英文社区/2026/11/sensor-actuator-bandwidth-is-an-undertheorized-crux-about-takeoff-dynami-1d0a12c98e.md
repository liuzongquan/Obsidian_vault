---
title: "sensor-actuator bandwidth is an undertheorized crux about takeoff dynamics"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-27T03:55:00+08:00"
link: "https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about"
tags: ["传感器带宽", "起飞动力学", "AI安全"]
---

# sensor-actuator bandwidth is an undertheorized crux about takeoff dynamics

LessWrong文章提出传感器与执行器带宽是讨论AI起飞速度时被低估的关键变量，并建议比较工具调用的信息交换与时间成本。

[阅读原文](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about)

## 内容

*epistemic status: written quickly, been annoyed for years that this isn't common language*.

[software-only singularities](https://www.forethought.org/research/will-ai-r-and-d-automation-cause-a-software-intelligence-explosion) differ from other scenarios because the physical world is hard. However, epistemology and philosophy of science has so far underperformed in measuring "complexity" of different disciplines/paradigms, so its hard to identify cruxes[[1]](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about#fnl5n1yycd4m)[[2]](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about#fnlg0frgi8r1).

Many people grant full unemployment of whitecollar people and cyberoffensive armaggedon as natural consequences of the current RSI paradigm without being able to visualize bio-offensive uplift, robotics, nanotech, or really most elements of the non-laptop economy. In the beforetimes, an extreme end of FOOM discourse warned something like "for all we know, walltime between minimum viable AGI and greygoo could be seconds". This upper bound of doom required minimum viable AGI to improve itself and that the exponential would take it to an intelligence level that **one-shots** nanotech without really having to pass through an intelligence level that could only figure out nanotech **eventually with a lot of trial and error**.

Besides ways we can disagree about the differential equation governing RSI, we can also disagree about the difficulty of disciplines/fields/sciences. Toolcalls like "cargo build" can actuate lots of code and sense rich error messages in milliseconds, whereas toolcalls like "have a taskrabbit contractor order a protein from a synthesis lab" will take a few days and might exchange fewer bits. Plotting toolcalls on a chart to understand exchange of bits, walltime cost, other notions of cost would help us to forecast "how long until skynet is self sufficient / self replicating robot factories", "how long till greygoo", "how expensive is an AI uplifted gain of function bioterrorist lab to run", etc.

My intuition is that, in the current RSI methodology, there will be a long slog through intelligence levels that could solve robotics, pandemics on purpose, and nanotech only given a ton of affordances through toolcalls and walltime (and we may even be able to restrict those affordances effectively!) before intelligence levels that can one-shot robotics, pandemics on purpose, and nanotech. I think whether or not my intuition is right is very important if we want to prepare for what the world might look like at the end of 2027, 2028, or whatever.

Somewhere in the sequences it was said that an ASI could blow past newton and get all the way to einstein from three frames of an apple falling ([titotal provided detailed disagreements!](https://www.lesswrong.com/posts/ALsuxpdqeTXwgEJeZ/could-a-superintelligence-deduce-general-relativity-from-a)). Eliezer seems to (at least back then) believe that there is no law against oneshotting science. In my slapdash formalism, this is saying: fixing a theory, the required sensor-actuator bandwidth to solve that theory is a decreasing function of intelligence, tending to zero asymptotically.

## some slapdash mathy language

let's use the standard model of agency (i.e. [an old school RL textbook](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8qL0hsNDF6c5q1E0ZpcKpxe_cZ6hBBtgVk0dkcpT81Y8amgAwU3gGBJCr&s=10)), without the problematization / closer look in the [embedded agency](https://www.lesswrong.com/s/Rm6oQRJJmhGCcLvxh) sequence. Fix some agent .

A *theory* is a discipline of predicting or engineering a class of phenomena. Examples of "theories" might be thermodynamics, nanotechnology, welding, virus design, or the gaps between prime numbers.

A theory  is *solved* by an agent when the agent can precisely engineer that phenomenon into particular configurations or outcomes (up to some satisfying degree). We can write down the judgment  when the agent  has solved .

An *intelligence* level  is, idk IQ or whatever but more well-behaved at the tails and objective / substrate-independent / not overly tuned to the human case. I will use struct projection notation  to describe the intelligence of an agent.

A *sensor-actuator bandwidth*  is the amount of bits that can be exchanged by toolcalls.

*toolcalls*  are the zoo of channels you get by fixing a way of sensing and a way of actuating.

A toolcall is assigned a cost , which we can think of as some function of walltime, money, and either the amount it increases attack surface or the amount it increases the probability of principals/overseers sabatoging.

restating the above conjecture:  where  are each functions of .

Fable 5.2 fleshed out the details (sorry):

> Your hyperbola is nearly right, but I'd change it in two ways: add a **floor** (it shouldn't tend to zero) and read your  as a **threshold** (a vertical asymptote).
>
> ## The required-bandwidth curve
>
> Let  be the bits of sensor-actuator exchange that an agent at intelligence  needs to solve :
>
> and  for . This is your  with , plus a constant. Each parameter means something:
>
> * **, the threshold.** Below it, no amount of lab time helps, like a chimp with infinite pipettes.
> * **, the floor.** This is the irreducible empirical content of : roughly , the bits needed to pick the true theory out of the agent's prior. No intelligence extracts more than one bit per bit. For prime gaps the floor is 0, because it's all thinking.
> * **, the substitution rate.** This is how much trial and error can stand in for thinking, and it sets how long the slog region is.
>
> One way to derive the shape: say the agent extracts a fraction  of the information an ideal Bayesian would get from each bit, so . If $\eta$ saturates as , you get the formula above with .
>
> ## Toolcalls and cost
>
> Give each toolcall  a yield , the bits *about T* per call, and a cost  (renamed so it doesn't clash with your constant ). The yield has to be indexed by , because compiler errors carry no bits about protein folding.
>
> For an affordance set , the best exchange rate is
>
> Let  be the bits about  already in hand, such as the training corpus. Then the cost to solve is
>
> and the judgment  holds once the agent has spent .
>
> ## What this buys you
>
> * **One-shotting** is , so .
> * **The Eliezer claim** ([That Alien Message](https://www.lesswrong.com/posts/5wMcKNAwB6X4mp9og/that-alien-message), I believe) says  is tiny for physics. The seconds-to-greygoo claim says  and that RSI drives  far past  quickly.
> * **Your slog claim** says that for robotics, bio and nanotech, either  or  is large relative to how fast  grows. Then  is dominated by , and  is terrible for wet-lab toolcalls.
> * **Affordance restriction** is the policy lever. Shrinking  lowers , which scales up, but it does nothing once.
>
> With an RSI trajectory  and cost as walltime, the solve time is the first  where the rising curve  crosses the falling curve . That picture separates the three cruxes: the RSI differential equation, the theory's , and the toolcall zoo's .
>
> ## Caveats to flag in the post
>
> 1. **has no units, so the**  **shape is partly a gauge choice.** You can rescale  to make any decreasing curve a hyperbola for one theory. The scale-free content is the threshold, the floor, the monotonicity, and how the curves of different theories compare.
> 2. **Compute is hidden.** Nanotech formally reduces to known physics, so its floor is arguably about 0, and the real obstacle is that deriving it from first principles is intractable. Experiments substitute for compute, so honestly . I think much of the actual disagreement sits here.
> 3. **Serial depth.** Total bits ignores that some experiments can't be parallelized or sped up, such as cell cultures and fatigue tests. You may want a per-toolcall latency floor separate from .
>
> I can draft this as a section in your voice, or sketch the crossing-curves chart, if either would help.

# if we understood the complexity landscape of "theories" in this way, futurists would predict more accurately and argue more cruxily

When people attempt to reason about robotics design and manufacturing timelines as a function of RSI, people have a variety intuitions about how hard different interactions with the physical world are. How much time do we buy because skynet has to debug the dust getting in the crevices of the robot's arms? Will 2027's AIs oneshot pandemics or require trial and error in a distributed taskrabbit wetlab? It might be nice if futurists bottomed out their disagreements in the numerical properties of the formalism presented here.

It looks to me like a methodology for estimating sensor-actuator complexity of different theories (most classically in the x-risk literature robotics, biology, and nanotech) would put us in a better spot!

1. **[^](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about#fnrefl5n1yycd4m)**

   claude reports that this claim is "half justified and overstated", pointing me to [formal learning theory](https://plato.stanford.edu/archives/spr2021/entries/learning-formal/) and a bunch of other stuff. Claude wants me to say this instead:

   > Philosophy of science and neighboring fields have several notions of a discipline's "complexity" (mind-change bounds in formal learning theory, bibliometric hardness, falling research productivity, expected information gain per experiment), but none gives required interaction with the world as a function of the reasoner's intelligence, comparable across disciplines. So the cruxes get named qualitatively (experiment time, data needs, compute bottlenecks) without a shared unit to negotiate them in.
2. **[^](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about#fnreflg0frgi8r1)**

   recent discussion of [Amdahl's law](https://www.lesswrong.com/posts/bMsQ44sKqrFWjuHPb/on-the-brutality-of-amdahl-s-law) is also important/relevant.

  
  
[Discuss](https://www.lesswrong.com/posts/M9QrTzASRb6DfWric/sensor-actuator-bandwidth-is-an-undertheorized-crux-about#comments)
