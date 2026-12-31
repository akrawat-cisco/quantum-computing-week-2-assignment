# Quantum Computing – Week 2 Assignment

**Quantum Circuit Design and Entanglement**
QuantumX · Quantum Computing with Qiskit: From Fundamentals to Quantum Algorithms (Sessions 3 & 4)

**Participant:** Akash · GitHub: [akrawat-cisco](https://github.com/akrawat-cisco)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akrawat-cisco/quantum-computing-week-2-assignment/blob/main/Week2_Circuit_Design_and_Entanglement.ipynb)

---

## Overview

This repo has my Week 2 work: single-qubit gates, two-qubit systems, the CNOT gate,
Bell states, and separable vs entangled states, all built and simulated in Qiskit. The
notebook has been run top to bottom, so every circuit diagram, statevector and histogram
is saved in it.

The sessions already covered the standard examples, so for each task I tried
something different: other input states, extra measurement bases, and comparisons
designed to isolate one idea at a time. The table under "Tasks completed" summarises
what I did.

## Repository structure

```
.
├── README.md                                   ← this summary
├── Week2_Circuit_Design_and_Entanglement.ipynb ← full assignment (code, outputs, explanations)
├── requirements.txt
└── images/                                     ← figures exported by the notebook
```

## Tools

Python 3.11 · Qiskit 2.6.3 · Qiskit Aer 0.18.4 · NumPy 2.4.6 · Matplotlib · pylatexenc, sympy (circuit/LaTeX drawing)

## How to run

**Colab:** click the badge above, then *Runtime → Run all*. The first cell installs Qiskit.

**Locally:**
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Week2_Circuit_Design_and_Entanglement.ipynb
```

All shot-based runs use fixed seeds, so you'll get the same counts shown here.

## Tasks completed

| Task | What the session did | What I did beyond it |
|---|---|---|
| 1. Quantum gates | X/Y/Z/H/S/T on \|0⟩, \|1⟩, \|±⟩; rotations at 4 angles | gates on **\|+i⟩** as well; full 0–2π sweeps of RX/RY/RZ; RX(π) = −iX and RX(2π) = −I; Aer samples vs cos²(θ/2) |
| 2. Multi-qubit systems | tensor products of simple states | a product state with **complex amplitudes**, worked out by hand; showed the `np.kron` order pitfall; marginals from shots |
| 3. Controlled operations | CNOT truth table | plus **superposed control**, **phase kickback** (target \|−⟩) and **H-sandwich reverses CNOT** |
| 4. Entangled states | Φ⁺, then X/Z for the rest | all four Bell states from one circuit with different inputs; correlations in **Z and X bases** |
| 5. Separable vs entangled | H⊗H vs a Bell state | two states with **identical single-qubit statistics**, one product and one entangled; tested with ad−bc, purity, entropy |

---

## 1. Exploring quantum gates

Every single-qubit gate is a rotation of the Bloch sphere, and what a gate visibly does
depends on the input:

| Input | X | Y | Z | H |
|---|---|---|---|---|
| \|0⟩ | \|1⟩ | i\|1⟩ (= \|1⟩ up to phase) | \|0⟩ (no change) | \|+⟩ |
| \|+i⟩ | \|−i⟩ | **\|+i⟩ (no change)** | \|−i⟩ | \|−i⟩ (up to phase) |

Y leaves |+i⟩ alone because |+i⟩ lies on Y's rotation axis. On |+i⟩ the probabilities
stay at 50/50 for every gate, since they only move the state around the equator.

![Gates on Bloch sphere](images/task1_pauli_hadamard_bloch.png)

Rotation gates trace out circles about their axes. RX on |0⟩ passes through −y (complex
amplitudes), RY passes through +x (real amplitudes), and RZ on |+⟩ stays on the equator:

![Rotation sweeps](images/task1_rotation_sweeps.png)

I also found that RX(π) = −iX (the same operation as X, with a global phase), and that a
full 2π rotation gives −I rather than I. Aer samples of RY(θ)|0⟩ match P(0) = cos²(θ/2),
e.g. 0.748 measured vs 0.750 predicted at 60°:

![RY measurement](images/task1_ry_measurement.png)

## 2. Multi-qubit systems

The two qubits are prepared independently: q0 = RY(π/3)|0⟩ = (√3/2, 1/2), and
q1 = SH|0⟩ = (1, i)/√2. By hand, with |ψ⟩ = |q1⟩ ⊗ |q0⟩:

| \|q1 q0⟩ | Amplitude | Probability |
|---|---|---|
| 00 | √3/(2√2) ≈ 0.612 | 0.375 |
| 01 | 1/(2√2) ≈ 0.354 | 0.125 |
| 10 | i√3/(2√2) ≈ 0.612i | 0.375 |
| 11 | i/(2√2) ≈ 0.354i | 0.125 |

Each amplitude is (q1 amplitude) × (q0 amplitude). Qiskit's statevector matches
`np.kron(q1, q0)` exactly. `np.kron(q0, q1)` does **not** match: it swaps the 01 and 10
entries, because Qiskit writes qubit 0 on the right.

![Product circuit](images/task2_product_circuit.png)
![Product histogram](images/task2_product_histogram.png)

From 4,000 shots: P(q0=0) = 0.740 and P(q1=0) = 0.508. Their product, 0.376, matches the
measured P(00) = 0.375, so the qubits are independent.

## 3. Controlled operations (CNOT, control q0 → target q1)

| Input \|q1 q0⟩ | Output | Target flipped? |
|---|---|---|
| 00 | 00 | no |
| 01 | 11 | yes |
| 10 | 10 | no |
| 11 | 01 | yes |

![Truth table histograms](images/task3_truth_table_histogram.png)

On basis states the CNOT is a classical XOR. With non-basis inputs it does more:

- **Control in |+⟩** gives the Bell state (|00⟩ + |11⟩)/√2. **Control at 75/25** gives √3/2 |00⟩ + 1/2 |11⟩: outcomes still perfectly correlated, but not 50/50.

  ![Superposed control](images/task3_superposed_control.png)

- **Phase kickback:** with the control in |+⟩ and the target in |−⟩, the *target* stays the same and the *control* flips to |−⟩. |−⟩ is an eigenstate of X with eigenvalue −1, so the "flip" becomes a −1 phase on the control's |1⟩ branch.

  ![Kickback circuit](images/task3_kickback_circuit.png)
  ![Kickback Bloch](images/task3_kickback_bloch.png)

- **(H⊗H)·CNOT(0→1)·(H⊗H) = CNOT(1→0)**, checked with `Operator.equiv`. In the ± basis, control and target swap roles.

## 4. Bell states

One circuit, `X^y ⊗ X^x` → H(q0) → CNOT(0→1), gives all four Bell states depending on the
input bits (fidelity 1.0000 for each):

| x | y | State |
|---|---|---|
| 0 | 0 | Φ⁺ = (\|00⟩ + \|11⟩)/√2 |
| 1 | 0 | Φ⁻ = (\|00⟩ − \|11⟩)/√2 |
| 0 | 1 | Ψ⁺ = (\|01⟩ + \|10⟩)/√2 |
| 1 | 1 | Ψ⁻ (up to a global phase) |

![Bell circuit](images/task4_bell_circuit_phi_minus.png)

**Z-basis measurements:** Φ states always agree, Ψ states always disagree. Φ⁺ and Φ⁻ look
identical in this basis.

![Bell Z histograms](images/task4_bell_z_histograms.png)

**X-basis measurements** (H on both qubits before measuring) reveal the sign:

![Bell X histograms](images/task4_bell_x_histograms.png)

| State | ⟨ZZ⟩ | ⟨XX⟩ | P(q0 = 0) |
|---|---|---|---|
| Φ⁺ | +1 | +1 | 0.50 |
| Φ⁻ | +1 | −1 | 0.50 |
| Ψ⁺ | −1 | +1 | 0.50 |
| Ψ⁻ | −1 | −1 | 0.50 |

The correlations are perfect in **two bases at once**, which ordinary pre-set classical
values can't reproduce. Each qubit on its own is still a fair coin, so the information is
entirely in the correlation, and entanglement can't be used to send a signal.

## 5. Separable vs entangled

I picked two states where **each qubit on its own has P(0) = 0.75**:

- separable: RY(π/3) on both qubits, giving |a⟩⊗|a⟩ = [0.75, 0.433, 0.433, 0.25]
- entangled: RY(π/3) on q0, then CNOT, giving √3/2 |00⟩ + 1/2 |11⟩ = [0.866, 0, 0, 0.5]

![Separable circuit](images/task5_separable_circuit.png)
![Entangled circuit](images/task5_entangled_circuit.png)
![Histogram comparison](images/task5_histogram_comparison.png)

| | P(q0 = 0) | P(q1 = 0) | P(qubits agree) |
|---|---|---|---|
| Separable | 0.746 | 0.758 | 0.629 (theory 0.625) |
| Entangled | 0.753 | 0.753 | 1.000 |

The single qubits look the same in both states. Only the joint statistics differ. Formal tests:

| Test | Separable | Entangled |
|---|---|---|
| \|ad − bc\| (0 ⇔ product state) | 0 | 0.433 |
| purity of q0 alone | 1 | 0.625 (mixed) |
| entanglement entropy | 0 bits | 0.811 bits |
| length of q0's Bloch vector | 1 | 0.5 |

![Reduced Bloch vectors](images/task5_reduced_bloch.png)

In the entangled state, each qubit's Bloch vector shrinks inside the sphere. The
information it's missing is stored in the correlation between the two qubits.

## Conclusion

1. Single-qubit gates are rotations, and whether a gate visibly changes a state depends on that state.
2. Independent qubits combine by the tensor product, with amplitudes and probabilities multiplying, and the `kron` order has to follow Qiskit's |q1 q0⟩ convention.
3. CNOT is XOR on basis states, but it entangles a superposed control, kicks phase back from a |−⟩ target, and reverses direction under Hadamards.
4. The four Bell states differ in whether the qubits agree in Z and in X, and each single qubit is always 50/50.
5. Entanglement can't be seen one qubit at a time. It only shows up in joint statistics, and it needs a two-qubit gate to create.
