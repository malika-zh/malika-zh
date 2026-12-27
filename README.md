# Malika Zhanbolatova

**Computational Physics · Systems Engineering · Scientific Compilers**

I build research-oriented simulations, numerical diagnostics, and custom tooling from first principles—primarily in **C++17** (`Eigen`) and **Python** (`Taichi`, `NumPy`, `PyTorch`). My work focuses on bridging physical intuition with rigorous verification: checking invariants, mapping failure modes, and understanding where models break down under noise or finite precision.

---

### Selected Research & Systems Work

| Repository | Stack | Core Focus |
| :--- | :--- | :--- |
| **[aether-lang](https://github.com/malika-zh/aether-lang)** | C++17, Bytecode VM | Statically-checked compiler for physics modeling with compile-time SI dimensional analysis (`m`, `s`, `kg`), recursion, and a custom stack VM. |
| **[inverse-ising-noise-cpp](https://github.com/malika-zh/inverse-ising-noise-cpp)** | C++17, Eigen | Inverse 2-qubit Ising parameter recovery under dephasing noise, quantifying bias from model misspecification and identifiability spikes. |
| **[peps-ising-cpp](https://github.com/malika-zh/peps-ising-cpp)** | C++17, Eigen | Experimental 2D PEPS Ising simulator with 5-indexed site tensors, Simple Update bond weights, and exact $2 \times 2$ invariant checks. |
| **[mps-ising-cpp](https://github.com/malika-zh/mps-ising-cpp)** | C++17, Eigen | 1D Matrix Product State simulator for the transverse-field Ising model with truncation diagnostics. |
| **[orbital-symplectic-diagnostics](https://github.com/malika-zh/orbital-symplectic-diagnostics)** | Python, NumPy | Benchmarks of Velocity Verlet vs. RK4 on 2- and 3-body orbital grids, mapping energy drift and angular momentum conservation failure modes. |
| **[01-renderer (AetherGPU)](https://github.com/malika-zh/01-renderer)** | Python, Taichi | GPU-accelerated real-time path tracer with depth of field, procedural textures, and Lambertian / metallic / dielectric (Schlick Fresnel) materials. |

*Additional experiments:* [`qaoa-noise-crossover`](https://github.com/malika-zh/qaoa-noise-crossover) (noisy quantum optimization benchmarks), [`parrondo-paradox`](https://github.com/malika-zh/parrondo-paradox) (Markov chains & RNG failure modes), and early GPU/RL foundations (`02-dqn-gridworld`, `03-fractals`, `04-butterfly-effect`).

---

### Writing & Background

- **Book:** Author of self-authorized book ***Code of Reality***, exploring the intersection of mathematics and programming.
- **Currently:** Computer Science Foundation student, developing research portfolios in computational physics and software systems.

### Technical Stack

- **Systems & Compute:** C++17, Eigen, Custom Bytecode VMs, Git
- **Scientific & GPU:** Python, NumPy, Pandas, Matplotlib, Taichi, PyTorch
- **Visualization & Tools:** Pygame, HTML5 Canvas, Google Colab, Unity

---

*All projects listed above include reproducible build instructions, diagnostics, and explicit scope notes.*
