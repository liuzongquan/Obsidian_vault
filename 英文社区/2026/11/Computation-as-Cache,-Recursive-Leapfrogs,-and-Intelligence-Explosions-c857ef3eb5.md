---
title: "Computation as Cache, Recursive Leapfrogs, and Intelligence Explosions"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-11-06T10:53:42+08:00"
link: "https://discuss.huggingface.co/t/computation-as-cache-recursive-leapfrogs-and-intelligence-explosions/191491"
tags: ["计算即缓存", "推理轨迹", "递归自我改进"]
---

# Computation as Cache, Recursive Leapfrogs, and Intelligence Explosions

论坛长文提出将计算视为缓存、用推理轨迹训练跨步预测模型以实现计算跳跃，并讨论递归改进的可行性。

[阅读原文](https://discuss.huggingface.co/t/computation-as-cache-recursive-leapfrogs-and-intelligence-explosions/191491)

## 内容

I’m interested in how far we can leapfrog computation by treating computation as cache—especially when the process that discovers the next compression becomes something we can compress.

In his [Stanford HAI conversation](https://www.youtube.com/watch?v=ooGKNwJWdb8&t=1386s), Jeff Dean questioned whether a recursive improvement loop could run infinitely fast, given the physical work required. My question concerns how recursively learned compression changes the work required by subsequent loops, including the work of producing the next compression.

To make that question concrete, I need to explain what I mean by inference rollouts, backtracking, and leapfrogging.

## 1. Learn the relationship between a computation and its endpoint

Give a base model an input x, and retain its inference rollout:

\tau(x)=(s\_0,s\_1,\ldots,s\_T),\qquad y=H(s\_T).

Here, s\_t represents the computational state at step t, including the context necessary to continue the computation. The endpoint y is the result we care about.

In a language-model example, the rollout could be a sequence of reasoning and generation steps ending in an answer. My “predict the last token” intuition concerns predicting the terminal answer or answer-bearing state. The original input remains available.

These rollouts become training data for a second model. Instead of learning only the next transition, it learns relationships between states separated by many transitions:

J\_\phi(x,s\_t,\Delta)\approx s\_{t+\Delta}.

The parameter \Delta specifies how much computation the model is being asked to skip.

An endpoint predictor is a special case:

A\_\phi(x,T)\approx y.

**This is the first leapfrog: a learned operation replaces the execution of a longer composed operation.**

The model is trained on the consequences of running the original computation. Its artifact becomes a reusable representation of those consequences. The empirical question is how broadly that representation generalizes beyond the rollouts used to train it.

For stochastic computations, we also need to specify the target: reproduce a particular seeded execution, reproduce an output distribution, or produce any answer satisfying the task. Those are different learning problems.

## 2. What I mean by working backwards

Once the second model predicts an endpoint, the original input and the proposed endpoint can jointly constrain the computation between them.

A backward model could learn:

B\_\psi(x,\hat y)\longrightarrow c,

where c is a representation connecting the proposed result to the original problem.

That representation could take several forms.

**A solution witness.** For a constraint problem, the model predicts a satisfying assignment; for a proof problem, it predicts a derivation that can be checked. The witness can be much shorter than the search that originally discovered it.

**A trajectory bridge.** Given two computational states, the model predicts an intermediate state consistent with both boundaries:

B\_\psi(x,s\_a,s\_b,a,b)\longrightarrow
\hat s\_{\lfloor(a+b)/2\rfloor}.

The two resulting gaps can then be filled concurrently. Repeating this gives a tree of reconstructions instead of requiring every predicted state to wait for the preceding state. This kind of endpoint-conditioned midpoint construction has a direct precedent in [Sub-Goal Trees](https://arxiv.org/abs/1906.05329).

**A compact rule for the intervening computation.** The model predicts an operator, program, or parameterized representation from which the relevant intermediate relationships can be recovered when needed.

This is the more precise version of my “predict the endpoint and work backwards in a single jump” proposal: **learn the endpoint and a compact representation of its relationship to the input, potentially producing both in a small number of model evaluations.**

For example, if a process repeatedly applies

s\_{t+1}=s\_t+3,

then its endpoint is

s\_T=s\_0+3T,

and any intermediate state can be recovered from the endpoint:

s\_t=s\_T-3(T-t).

The progression can be represented and queried without executing every preceding addition. This is an exact algebraic example of the structure a model would need to learn.

The required output matters. Predicting a compact rule can save both work and sequential depth. Reconstructing an entire T-step trajectory still requires producing that trajectory. Recursive midpoint prediction can reduce sequential prediction rounds to logarithmic depth with enough parallelism, while the number of states produced remains proportional to T.

Likewise, the final result of a general computation may correspond to many histories. A backward model might recover a valid compatible history, a useful certificate, or a distribution over possibilities. Recovering the exact original history is a stronger requirement.

## 3. Train progressively longer jumps

There is a concrete way to build the inference hierarchy.

Let F\_x be the base transition on the full computational state. Train one jump operator to approximate two transitions, another to approximate four, then eight, and so on:

J\_k\approx F\_x^{\,2^k}.

The next jump can be trained using compositions of the preceding jump:

J\_{k+1}(s)\approx J\_k(J\_k(s)).

This is recursive compression within inference. Earlier learned shortcuts provide training material for later shortcuts.

[Progressive Distillation](https://arxiv.org/abs/2202.00512) provides a concrete diffusion example of repeatedly reducing sampling steps. [Shortcut Models](https://arxiv.org/abs/2410.12557) learn generation steps conditioned on the requested step size.

The important question is how the resulting operator behaves relative to the original task. Agreement between two learned shortcuts is useful training evidence, but both could agree on an incorrect result. We need a task-level accuracy criterion, and where available, a checker for the proposed result or connection.

A practical system could propose an endpoint, reconstruct the needed relationship, check it, and use the base procedure to resolve rejected proposals or uncertain gaps. Whether this saves computation depends on the cost of all those operations.

## 4. Then learn jumps through the process that produces the jumps

The next recursion has a different target.

Let Z represent the current improvement system: its base model, shortcut models, relevant optimizer state, available data, and configuration. Let an improvement procedure perform:

\mathcal U:Z\longrightarrow Z'.

That procedure might generate rollouts, identify useful jumps, train a shortcut model, evaluate its failures, and produce an improved artifact.

Now retain records of those improvement runs. A higher-level model could learn:

M\_\omega(Z,k)\approx\mathcal U^k(Z).

Its output might be updated parameters, a compact adapter, a new jump operator, or a procedure that produces one.

**The first hierarchy skips inference steps. This hierarchy skips steps in the procedure that creates or improves the inference shortcuts.**

For this to work, the higher-level model needs information about the process it is replacing: starting artifacts, task conditions, training choices, resulting artifacts, evaluation outcomes, and costs. Ordinary answer traces alone would not specify that training transformation.

[HyperNet Fields](https://arxiv.org/abs/2412.17040) supplies a relevant example of learning weight-training trajectories as functions that can be queried at a desired optimization stage. The further question I’m asking is whether the procedure that learns such a function can itself become the target of another learned shortcut.

Further nesting would repeat that construction over the procedures producing those procedures. Each level needs its own input representation, target, accuracy criterion, and cost accounting.

## 5. Which problem families could support this?

I think we can classify candidate families by the structure that makes their computation compressible.

| Problem structure | What a model could learn to produce | What would make the leapfrog useful |
| --- | --- | --- |
| **Compactly composable transitions** | An operator replacing a long sequence of transitions | The composed operator stays compact and cheap to apply |
| **Expensive search with a short checkable solution** | An endpoint plus an assignment, derivation, or other witness | Producing and checking the witness costs less than the avoided search |
| **Goal-conditioned trajectories with reusable intermediate structure** | Bridges, checkpoints, or a recursively generated plan | Endpoint conditioning reduces search or sequential reconstruction depth |
| **Repeated numerical processes with predictable outcomes** | A distant state, approximate solution, or compact trajectory representation | Approximation errors remain controlled at the required accuracy |
| **Related training or optimization tasks** | Parameters, adapters, updates, or a representation of the optimization trajectory | The tasks share enough structure for the learned procedure to generalize |
| **Procedures that construct these shortcuts** | A new shortcut artifact or a cheaper construction procedure | The higher-level prediction remains cheaper after its own preparation and checking costs |

These categories can overlap. A problem might have both a compact composed transition and an easily checked endpoint. Another might permit useful approximate endpoint prediction while making full trajectory reconstruction expensive.

One sufficient structural condition can be stated precisely.

Suppose a sequence of operations has a compact summary c, and summaries can be composed with an operation \odot. Let E(c,s) apply a summary to a state. Require:

E(c\_2\odot c\_1,s)
=
E(c\_2,E(c\_1,s)).

If summaries remain bounded in size and cheap to evaluate as the represented sequence grows, then a prepared summary can replace the whole sequence.

Affine transformations over a fixed finite field give an exact example. Two transformations compose as:

(a\_2,b\_2)\odot(a\_1,b\_1)
=
(a\_2a\_1,\;a\_2b\_1+b\_2).

A long sequence can therefore be summarized by one pair. Once that pair is prepared, each new starting value needs one application of the composed transformation.

Preparing the summary still costs something. If every query supplies a new long sequence of independently chosen transformations, reading and combining that sequence remains part of the work. Reuse across inputs is what makes the prepared artifact valuable.

This suggests a concrete learning target: discover a compact representation in which the relevant computations compose reliably, then learn to produce that representation from the available task conditions.

For search problems, a different structure matters. A model that proposes a valid solution can avoid the search that would have found it. But cheap verification does not guarantee that a learned model can cheaply find solutions for every instance. The distribution of problems and the rate of failed proposals are part of the claim.

## 6. A proposed definition we could test

For a specified task family, input distribution, and accuracy requirement, I would call a learned shortcut useful when:

1. A reusable trained artifact handles new instances from that family.
2. Its outputs satisfy the stated task criterion.
3. Its model size, memory use, and preparation cost stay within declared bounds.
4. Its total cost—including reconstruction, checking, and fallback—is lower over its intended reuse horizon.

Let:

* B be the total preparation cost: rollout generation, training, selection, and validation.
* N be the number of subsequent uses.
* C\_J(x) be the cost of predicting the endpoint or jump.
* C\_B(x) be the cost of any backward reconstruction.
* C\_V(x) be the cost of checking the result.
* C\_R(x) be the cost of the reference procedure.
* I\_{\mathrm{fallback}}(x) indicate that the reference procedure must be used.

Then an amortized cost criterion is:

\frac{B}{N}
+
\mathbb E\!\left[
C\_J(x)+C\_B(x)+C\_V(x)
+I\_{\mathrm{fallback}}(x)C\_R(x)
\right]
<
\mathbb E[C\_R(x)].

All terms need the same resource unit—such as operations or measured device time.

For tasks with a sound certificate checker, accepted shortcuts can carry an exact correctness guarantee within that checker’s scope. For approximate tasks, we need to state the error or quality criterion instead.

We should also report sequential depth separately from total work. A constant number of model evaluations can be valuable while still depending on model size, input length, output length, numerical precision, or the amount of parallel hardware used.

A family would support **recursive application through several levels** if the corresponding construction and improvement procedures also satisfy these conditions, with every actual preparation cost counted once.

That makes continued acceleration a property to establish about the hierarchy. We would need to show that compactness, accuracy, and net savings survive the transition from solving problems to constructing solvers and then constructing solver-construction procedures.

## 7. What would establish a transition?

A first experiment should separate four contributions:

1. **The original computation:** a base procedure that produces inference rollouts and gives us a reference for quality and cost.
2. **Endpoint prediction:** a model trained to predict the final result directly from the input.
3. **Backtracking and leapfrogging:** a model that also predicts intermediate jumps, reconstructs a connection between input and endpoint, or produces a compact rule for that connection.
4. **Learning how to produce the shortcuts:** a further model trained on records of constructing and improving those shortcut models.

Compare them at matched output quality. Count rollout generation, training, storage, prediction, reconstruction, checking, and fallback to the original procedure. Test new instances and new combinations of task structure. Where a fast exact algorithm exists, include it as a baseline.

The crucial result would be that the fourth system reduces the total cost of obtaining a useful new shortcut, beyond the savings from using the shortcut itself. Repeating that result across successive levels would provide evidence for continued recursive acceleration. Tracking where the gains shrink or disappear would help identify which problem families support it and what limits it.

### Acceleration and physical time

A literal finite-time singularity would require indefinitely continuing advancements whose physical durations add up to a finite total:

\sum\_{k=0}^{\infty}\Delta t\_k<\infty.

Here, \Delta t\_k is the time needed for the next advancement, including the work required to prepare, produce, and check it. Each term concerns an actual advancement under a stated capability criterion. Faster iterations alone do not establish that the infinite sum is finite, and a finite run of experiments cannot by itself establish the behavior of an indefinitely continuing sequence.

The experimentally accessible question is whether each successful compression also makes the next useful compression cheaper, and whether that advantage persists as the system improves. That would let us measure the proposed feedback mechanism and investigate whether it produces a change in the rate or character of improvement.

The question I want to formalize is therefore:

**Which families of computations admit compact, accurate leapfrogs—and which families retain that property when we apply the same method to the processes that discover and train those leapfrogs?**

If that property persists through recursive levels, it gives us a concrete mechanism to investigate for an intelligence explosion: computation saved as cache changing the cost of acquiring the next computational cache.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/computation-as-cache-recursive-leapfrogs-and-intelligence-explosions/191491)
