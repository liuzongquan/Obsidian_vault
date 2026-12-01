---
title: "Energy Accuracy Is Not Enough: A Structure-Aware Benchmark and Evaluation Protocol for Quantum Architecture Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.04845"
tags: ["HamQASBench", "量子架构搜索", "基准评测"]
---

# Energy Accuracy Is Not Enough: A Structure-Aware Benchmark and Evaluation Protocol for Quantum Architecture Search

提出量子架构搜索基准HamQASBench，发现仅用能量精度评估会掩盖纠缠与电子数错误等结构性问题。

[阅读原文](https://arxiv.org/abs/2607.04845)

## 内容

arXiv:2607.04845v3 Announce Type: replace-cross
Abstract: Quantum architecture search (QAS) for molecular ground states is usually evaluated by the energy error of the returned circuit, often alongside a gate count in each method's own gate set. These measures leave open whether a smaller circuit could reach the same accuracy, which ground state the circuit prepares, and whether the prepared state is entangled. We introduce HamQASBench, a benchmark of eleven molecular Hamiltonians on 4 to 14 qubits chosen to test these questions against known reference results. Its protocol counts gates in a common basis and compares circuit sizes with verified minima where available. It also checks which ground state each circuit prepares, how strongly each qubit is entangled with the rest, and how much probability lies outside the target electron-number sector. We evaluate five methods spanning four search approaches. For one molecule, chemically accurate circuits range from 2 to 62 gates, although two gates suffice to prepare a Hartree-Fock product state within chemical accuracy. Circuits with equal energies can prepare different ground states. Of the 25 circuits examined after they failed to reach chemical accuracy, 16 produce unentangled states, including one circuit with 231 CNOT gates. Six assign more than 0.0001 of their probability to states with the wrong number of electrons. Across four BeH2 instances from 8 to 14 qubits, the Hartree-Fock product state reaches chemical accuracy in only one. Together, these diagnostics reveal when a successful circuit uses more gates than necessary and when a circuit misses the entanglement or electron number of the target state.
