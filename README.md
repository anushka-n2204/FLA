# 🔬 AUTOMATA LAB — Formal Language & Automata Simulator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen)](https://anushka-n2204.github.io/FLA/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An interactive, single-file web simulator for **Formal Languages and Automata Theory (FLA)** featuring a Pumping Lemma non-context-freeness proof visualizer, a step-by-step Pushdown Automaton (PDA) simulator, and an interactive theory reference.

🔗 **Live App:** [anushka-n2204.github.io/FLA](https://anushka-n2204.github.io/FLA/)

---

## ✨ Features

### 1. Pumping Lemma Proof Visualizer (`L = {aⁿbⁿcⁿdⁿ | n ≥ 1}`)
- Configurable pumping length `p` and automatic string generation.
- Decomposition presets and custom `u v x y z` partitioning enforcing `|vxy| ≤ p` and `|vy| > 0`.
- Interactive pumping actuator (`i = 0, 1, 2, 3`) evaluating `s' = u vⁱ x yⁱ z` and detecting membership contradictions (`s' ∉ L`).
- Exhaustive partition proof matrix and automated proof walkthrough.

### 2. Pushdown Automaton (PDA) Simulator (`L = {0ⁿ1ⁿ | n ≥ 1}`)
- Formal 7-tuple visualization `M = (Q, Σ, Γ, δ, q₀, Z₀, F)` with an interactive SVG state transition graph.
- Live **Pushdown Store (LIFO Stack)** display showing stack height and top-of-stack transitions.
- **Step**, **Play**, and **Reset** execution controls with curated accept/reject presets (`000111`, `01`, `0011`, `001`, `011`, `001011`, `0001111`, `00011`, `ε`) or custom input strings over `Σ = {0, 1}`.
- Instantaneous Descriptions (IDs) and an exportable step-by-step transition log (`Copy Log`).

### 3. Theory & Concepts + Theme Support
- Interactive reference covering the Chomsky Hierarchy, PDA memory limitations, CFGs & parse tree pumping, and the Pumping Lemma principle.
- Built-in dark/light theme toggle.

---

## 🛠️ Tech Stack

- Pure HTML5, CSS3 (custom properties, dark/light themes), and vanilla JavaScript — zero external dependencies or build steps.

---

## 🚀 Run Locally

```bash
git clone https://github.com/anushka-n2204/FLA.git
cd FLA
open index.html   # or open directly in any modern browser
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
