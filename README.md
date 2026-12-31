# Dionyziuz

Open-source tools and machine-verified proofs to help mathematicians explore harder conjectures, catch subtle proof gaps early, and turn raw ideas into kernel-checked Lean 4 results — even on a single home GPU.

## Read this first

- **[Scale the Model, Scale the Harness: Unlocking a 2× Leap in Mathematical Reasoning](https://generativeai.pub/scale-the-model-scale-the-harness-unlocking-a-2-leap-in-mathematical-reasoning-231314ab3ea7)** — published in Generative AI on Medium, Nov 2026.
- **[Climbing Sideways: How to Supervise AI Math Harnesses in the Age of Lean 4](https://github.com/dionyziuz/proof_harness/blob/main/docs/articles/climbing-sideways-how-ai-harnesses-discover-new-math.md)** — the supervisory playbook and seven systems principles that turn long-running AI proof loops into machine-checked discoveries, and what they teach us about building any agentic harness that hits walls.

`proof_harness` wraps any language model in a human-in-the-loop verification loop: every proof step gets checked with real math tools, the loop remembers what worked, and a second pass tries to break the proof before it counts.

Across 300 hard math problems, a 27B model on one home GPU went from 12.7% to 26.7% solved. Muse went 22% to 46.3%. Gemini Flash went 33.7% to 55.3%. The loop fixed 16–33% of the problems each model got wrong on its own.

The takeaway: the verification setup around the model matters as much as the model — and anyone can use it.

## The code

[![Google DeepMind formal-conjectures](https://img.shields.io/badge/Google%20DeepMind-formal--conjectures%20merged-4285F4)](https://github.com/google-deepmind/formal-conjectures/pull/10232) [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-11-000039.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000039) [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-16-000035.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-16-000035) [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-16-000039.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-16-000039)

- **[proof_harness](https://github.com/dionyziuz/proof_harness)** — the human-in-the-loop proving harness, open source, with all test results and full exploratory Lean archives public so anyone can check them.
- **[pseudoprimes-order2-palomar](https://github.com/dionyziuz/pseudoprimes-order2-palomar)** — standalone Lean 4 formalization (7 pure-Mathlib theorems, joint work with **Joris Perrenet**) and companion manuscript (**[Read the PDF](https://github.com/dionyziuz/pseudoprimes-order2-palomar/blob/main/paper/main.pdf)**) on **base-2 pseudoprimes, reciprocal orders of 2, and Carmichael numbers** (formalizing Perrenet's exponent-lossless $S_2 \to P_2$ transfer law, explicit $F_2(x) < 5\sqrt{x}/\log x$, an unconditional balanced-corridor shifted-semiprime relativization barrier, subexponential $\mathrm{KS}(\varepsilon)$ upper & $\mathrm{SP}$ lower bounds, an Olson $p$-group adaptation of AGP 1994 for Carmichael numbers, and conditional $\mathrm{FS}(\theta \le 1/3)$ closure for Murty–Srinivasan).
- **[erdos243-palomar](https://github.com/dionyziuz/erdos243-palomar)** — standalone Lean 4 formalization (**registered in the Palomar Registry as [`PALOMAR-2026-12-11-000039`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000039)** and **merged into Google DeepMind's `formal-conjectures` in [PR #10232](https://github.com/google-deepmind/formal-conjectures/pull/10232)**) and 16-page manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos243-palomar/blob/main/paper/main.pdf)**) with machine-verified discoveries beyond literature on **Erdős Problem #243**. **Cited by [Wolfram MathWorld](https://mathworld.wolfram.com/SylvestersSequence.html)** (Jongsma 2026), which notes the Palomar Registry verified the AI-assisted Lean proofs. Erdős #263 variants are in [formal-conjectures PR #10724](https://github.com/google-deepmind/formal-conjectures/pull/10724), approved Dec 31, 2026 and awaiting merge.
- **[erdos257-palomar](https://github.com/dionyziuz/erdos257-palomar)** — standalone Lean 4 formalization (15 pure-Mathlib theorems across 3 elementary engines, packaged for the Palomar Registry) and manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos257-palomar/blob/main/paper/main.pdf)**) on **divergent-reciprocal Lambert subseries for Erdős Problem #257** (cyclotomic prime-window $Q_D$-invariance without Dirichlet $L$-functions, zero-density binary quadratic norm forms $a^2+b^2$ and $x^2+ky^2$, $S(Q_D)$ monoids, orthogonal cofinite prime parity-flip for $\omega/\Omega$, and general-base $P$-smooth divisible gaps). **Cited by [Wolfram MathWorld](https://mathworld.wolfram.com/ErdosProblems.html)** ("Reciprocal Mersenne numbers"), which notes the Palomar Registry verified the Lean formal proofs of these criteria.

## Proof harness in action: new discoveries on Erdős Problem #243

Benchmarks are one thing — pushing past known literature on a 60-year-old open math problem is another. As a real-world demonstration of what `proof_harness` makes possible for working mathematicians, applying it to **Erdős Problem #243** (human mathematical direction paired with LLM exploration and strict Lean 4 kernel checking) produced new, machine-checked theorems.

**The 60-year-old puzzle:** Take an infinite sequence of growing whole numbers where each term is roughly the square of the previous one, and add up their reciprocals ($1/a_0 + 1/a_1 + 1/a_2 + \dots$). Sylvester's classic sequence ($2, 3, 7, 43, 1807, \dots$, where each term is $a_{n-1}^2 - a_{n-1} + 1$) magically telescopes to an exact fraction: $1/2 + 1/3 + 1/7 + 1/43 + \dots = 1$. Since 1964, Paul Erdős, Ernst Straus, and Ronald Graham have asked: **is Sylvester's rule the only way such a fast-growing series can ever add up to a rational number?** The full conjecture is still open.

**Why our results are unique:** Rather than stopping at known bounds, the harness uncovered and machine-verified **three new results that go beyond the existing literature** — each backed by a complete, self-contained human proof in the **[paper](https://github.com/dionyziuz/erdos243-palomar/blob/main/paper/main.pdf)** and a zero-gap Lean 4 proof in **[erdos243-palomar](https://github.com/dionyziuz/erdos243-palomar)**:

1. **Controlling wobbly sequences, not just smooth ones:** Prior work mostly handled sequences whose growth drifts steadily in one direction. We proved that even if the running growth ratio oscillates up and down, any non-Sylvester rational counterexample must pile up at least linear upward "wobble" (positive variation) — and unless that wobble grows faster than linearly, its terms must eventually share **no common factors at all** (pairwise coprime).
2. **Exponential repulsion from exact squares:** Any hypothetical counterexample can't just miss Sylvester's formula — it is **exponentially pushed away** from exact squaring ($a_{n+1} = a_n^2$) at every large step. That immediately proves any sequence hitting exact squares infinitely often has an irrational reciprocal sum, and even coming linearly close to $a_n^2$ infinitely often forces the entire tail to lock onto Sylvester's recurrence.
3. **A razor-sharp cutoff at $[1/2, 3/2)$:** For rounded doubly-exponential sequences $\lfloor \alpha^{2^n} + c \rfloor$ (studied since Aho & Sloane, 1973), we pinned down the exact boundary: a base $\alpha > 1$ producing a rational reciprocal sum exists **if and only if** the shift $c$ lies in $1/2 \le c < 3/2$. At $c = 0$, that proves $\sum 1/\lfloor \alpha^{2^n} \rfloor$ is **irrational for every single $\alpha > 1$** — strengthening earlier results that only ruled out almost all $\alpha$.

*(Honest scope: this does not solve Erdős Problem #243 outright — it narrows any remaining counterexample down to a very tight corridor of wobbly, zero-collision-density, exponentially repelled sequences.)*

## Me

Chief AI Officer.
[LinkedIn](https://www.linkedin.com/in/edwin-jongsma) · [dionyziuz.com](https://dionyziuz.com) · [Medium](https://medium.com/@edwin.jongsma)
