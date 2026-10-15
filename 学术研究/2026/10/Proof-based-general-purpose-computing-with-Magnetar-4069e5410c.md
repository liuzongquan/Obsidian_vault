---
title: "Proof-based general-purpose computing with Magnetar"
source: "Microsoft Research Blog"
category: "学术研究"
score: 74
published: "2026-10-16T00:00:00+08:00"
link: "https://www.microsoft.com/en-us/research/blog/proof-based-general-purpose-computing-with-magnetar/"
tags: ["Magnetar", "零知识证明", "Microsoft Research"]
---

# Proof-based general-purpose computing with Magnetar

微软研究院发布Magnetar，可为Rust、Go、C程序生成可校验证明，平均比此前最快同类系统快10至39倍。

[阅读原文](https://www.microsoft.com/en-us/research/blog/proof-based-general-purpose-computing-with-magnetar/)

## 内容

![Magnetar proves a program's execution and returns a small proof that anyone can check, with security resting only on standard hash functions.](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/10/Magnetar-BlogHeroFeature-1400x788-1-1024x576.jpg)

## At a glance

* **A new form of computing**. Zero-knowledge proofs let you run a workload and receive, alongside the result, a short proof that the program ran correctly. Anyone can check the proof in milliseconds, without rerunning the program, without trusting whoever ran it, and without needing data on which the program was run.
* **Three grand challenges have stood in the way of broad adoption**: making proofs fast enough to produce, making them available to normal programs without cryptographic expertise, and resting them on cryptography that will still be trusted many decades from now.
* **Magnetar makes major progress on all three challenges.** It proves programs written in Rust, Go, or C, runs 10 to 39 times faster on average than the prior fastest comparable systems, and rests its security only on standard hash functions. It is the latest result of more than a decade of research at Microsoft Research on making zero-knowledge proofs practical.

## A new form of computing

Every result a computer produces comes with an implicit question: did the program run as claimed and produce correct outputs? Today, answering that question often requires a degree of trust alongside verification. We trust the operator, the vendor, the counterparty, or the agent, and we rely on contracts, audits, and logs to establish that trust.

Zero-knowledge proofs offer a fundamentally different approach to establishing trust. A program runs, and along with its output it produces a short proof, a cryptographic certificate that this program, on these inputs, produced this output. The proof is small and fast to check. Whoever receives it can confirm the result in milliseconds without rerunning the program, and can pass the proof on to anyone else who needs the same assurance. With the zero-knowledge property, the proof also reveals nothing about inputs that should stay private.

This changes what correctness means in the real world. A result no longer has to be trusted because of who produced it. It can be checked because of what accompanies it. An AI agent acting on someone’s behalf could attach a proof that each action complied with the policy it was given. Regulated financial institutions could prove that transactions were processed correctly without making their transactions public. These become possible once producing a proof is as routine as running the program.

## Three grand challenges

Zero-knowledge proofs were invented in the 1980s, and the ideas behind proving program execution have been around nearly as long. What has kept them from becoming a general tool is three challenges that have resisted being solved at the same time.

**Efficiency**. Producing a proof has historically taken millions of times more computation than running the program itself. Years of research have brought that overhead down, but the fastest systems have achieved their speed by making compromises elsewhere.

**Generality and usability.** Many proof systems require developers to manually rewrite their program as a cryptographic circuit, which is a fixed arithmetic description of that exact computation. This takes months. Every change to the application means a new circuit, and the translation is itself a frequent source of security bugs. A general-purpose alternative is to prove the execution of an ordinary processor, so that any compiled program can be proven as written. Until recently, that generality came at a steep cost in speed or security.

**Security.** A proof is only as strong as the cryptography beneath it. Many proof systems rest on elliptic curves, which can be broken by a sufficiently powerful quantum computer. Microsoft is addressing this problem with its Quantum Safe Program, which will move its products and services to post-quantum cryptography, a goal it [recently accelerated to 2029](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/). Post-quantum proof systems already exist, but some rest on lattice assumptions, and most rest on new cryptographic functions invented to reduce the cost of proving. These new cryptographic functions have not faced the decades of scrutiny given to the cryptography protecting today’s internet, and some rest on mathematical conjectures about error-correcting codes that have not been proven. They have bought their speed with strong assumptions.

Microsoft Research StorY

[![Abstract teal-toned image of aluminum cans viewed from above, overlaid with a network of connected flowchart shapes (rectangles, rounded nodes, and diamonds) linked by thin line.](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/06/OptiMind-TWLIFB-1200x627-1.jpg)](https://www.microsoft.com/en-us/research/story/optimind-when-the-system-meets-the-floor/)

## OptiMind: When the system meets the floor

A three‑month pilot in a Midwestern bottling plant shows what happens when AI moves beyond chat and into decision-making, where constraints shift, stakes are real, and answers must hold.

[Learn more](https://www.microsoft.com/en-us/research/story/optimind-when-the-system-meets-the-floor/)

Opens in a new tab

## More than a decade of work

For more than a decade, Microsoft Research has worked on making zero-knowledge proofs and verifiable computing practical. Early research followed two approaches, both practical only for small programs. [The first (opens in new tab)](https://dl.acm.org/doi/10.1145/2699436)  [(opens in new tab)](https://dl.acm.org/doi/10.1145/2699436)lets a verifier check a long computation through a short conversation with the prover using a technique called [the sum-check protocol (opens in new tab)](https://dl.acm.org/doi/10.1145/146585.146605), but this applied only to computations with a particular layered structure. [The second (opens in new tab)](https://eprint.iacr.org/2012/215)  [(opens in new tab)](https://eprint.iacr.org/2012/215)used elliptic-curve cryptography to create very small proofs for almost any computation. But this requires a one-time trusted setup involving secret information which, if leaked, could allow anyone to forge proofs. This approach is also vulnerable to quantum computers.

In 2019, a new zero-knowledge proof system called [Spartan](https://www.microsoft.com/en-us/research/publication/spartan-efficient-and-general-purpose-zksnarks-without-trusted-setup/) returned to the sum-check approach and made it work for general-purpose programs without a trusted setup. Spartan can also be instantiated with different cryptographic building blocks. That flexibility is what later allowed the proof system to be built on hash functions alone. A sequence of results then filled in the remaining pieces:

* [Phalanx (opens in new tab)](https://eprint.iacr.org/2021/1263), in 2021, showed how to exploit repetition, such as a processor running the same instruction cycle on every step, to prove computations an order of magnitude faster than Spartan. Magnetar’s processor description is built on this idea.
* [Nova (opens in new tab)](https://eprint.iacr.org/2021/370), [HyperNova (opens in new tab)](https://eprint.iacr.org/2023/573), [NeutronNova (opens in new tab)](https://eprint.iacr.org/2024/1606.pdf), [Neo and SuperNeo (opens in new tab)](https://eprint.iacr.org/2026/242) showed that stopping Spartan’s proving early, and folding the partial results together, makes it practical to prove computations of any size at far lower cost.
* [Brakedown (opens in new tab)](https://eprint.iacr.org/2021/1043), in 2021, introduced a fast hash-based commitment scheme and combined it with Spartan, giving the first Spartan variant whose security rests on standard hash functions.
* [Spice (opens in new tab)](https://eprint.iacr.org/2018/907), [Lasso (opens in new tab)](https://eprint.iacr.org/2023/1216), [Nebula (opens in new tab)](https://eprint.iacr.org/2024/1605), and then [Twist and Shout (opens in new tab)](https://eprint.iacr.org/2025/105) made the memory operations at the heart of a general-purpose processor inexpensive to prove, and [Jolt (opens in new tab)](https://eprint.iacr.org/2023/1217) showed that combining them with Spartan can efficiently prove the execution of a complete processor.
* Earlier this year, [Vega (opens in new tab)](https://eprint.iacr.org/2025/2094) applied this line of work to digital identity, proving facts from a government credential in [under a tenth of a second](https://www.microsoft.com/en-us/research/blog/vega-zero-knowledge-proofs-for-digital-identity-in-the-age-of-ai/).
* More recently, [BinarySpartan (opens in new tab)](https://eprint.iacr.org/2026/1656) brought Spartan to binary fields, where a processor’s logic and standard hash functions can be efficiently expressed. BinarySpartan also relies on [Ligerito (opens in new tab)](https://eprint.iacr.org/2025/1187), a Brakedown-style commitment scheme with much shorter proofs, and on [ring switching (opens in new tab)](https://eprint.iacr.org/2024/504), which makes it efficient to commit to vectors of bits.

Each of these solved a piece of the problem. Magnetar is where the pieces come together.

## Magnetar

[Magnetar](https://www.microsoft.com/en-us/research/publication/magnetar-high-speed-post-quantumrv64-zkvm-from-standard-hashes/) is a zero-knowledge virtual machine, or zkVM, and it makes major progress on all three challenges at once.

![Figure 1. Magnetar proves a program's execution and returns a small proof that anyone can check, with security resting only on standard hash functions. ](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/10/Magnetar_NEW_Summary_Simple.png)

Figure 1. Magnetar proves a program’s execution and returns a small proof that anyone can check, with security resting only on standard hash functions.

**It is general-purpose.** Magnetar proves the execution of RISC-V, an open processor architecture with mature compilers for every mainstream language. A developer writes a program in Rust, Go, or C, compiles it as usual, and Magnetar proves it as written. Consider what this means in practice. A business policy, a data pipeline, or an interpreter for the Ethereum Virtual Machine (EVM) is just a program, and the engineers who already maintain it can prove their executions exactly as written. As a result, proving stops being a specialist activity.

**It is faster than prior systems in the same class.** Magnetar proves 7.2 to 8.7 million processor instructions per second on a laptop. Across 15 benchmark programs, from cryptographic hashing to token transfers inside a small EVM interpreter, it is 10 to 39 times faster on average than the fastest existing zkVMs on the same machine, and more than 300 times faster than two others on a token-transfer benchmark. An optimized Magnetar proves 9.5–12.8 million cycles per second, which increases each speedup reported here by about 1.3×. Its proofs verify in about 12 milliseconds.

**Its security rests on standard cryptography.** Magnetar depends on a standard hash function such as SHA-256 or SHA-3, the same primitives that already protect every organization’s systems. It requires no elliptic curves, no lattices, no special-purpose hash functions, no trusted setup, and no unproven conjecture about error-correcting codes. Hash functions are the most thoroughly studied primitives in the cryptographic toolkit, and they are the basis of the stateless hash-based signatures that NIST standardized as its own conservative post-quantum option. For a system that must still be trustworthy in many decades to come, relying only on standard hash functions removes a cryptographic migration from the roadmap.

The same design decision pays a second dividend. Checking a Magnetar proof consists mostly of evaluating standard hash functions and binary-field arithmetic, which are exactly the operations Magnetar proves efficiently. Verifying a proof is therefore an ordinary workload for it. This is what allows Magnetar to prove computations of any size, by proving them in pieces and then combining the pieces. This also allows Magnetar to prove a long-running system such as a ledger or a blockchain.

The [technical paper](https://www.microsoft.com/en-us/research/publication/magnetar-high-speed-post-quantumrv64-zkvm-from-standard-hashes/) gives the full design, security analysis, and measurements.

## Looking ahead

Magnetar advances zero-knowledge proofs and verifiable computing to a stage where they can be built on the cryptography that organizations already trust, at speeds that make it usable, by engineers who write normal code. Magnetar enables a future where cryptographic proofs are a routine output of computation. We expect that technology leaders will stop asking *whether proofs of execution are practical* and focus instead on *which results* *would* *they prefer to verify rather than taking on trust*.

If you’re interested in exploring how zero-knowledge proofs can support your use case, we’d love to [hear from you (opens in new tab)](https://aka.ms/ZKP/Interest).

Opens in a new tab

The post [Proof-based general-purpose computing with Magnetar](https://www.microsoft.com/en-us/research/blog/proof-based-general-purpose-computing-with-magnetar/) appeared first on [Microsoft Research](https://www.microsoft.com/en-us/research).
