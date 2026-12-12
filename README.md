# Dionyziuz

[![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-11-000039.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000039)

Open-source tools and machine-verified proofs to help mathematicians explore harder conjectures, catch subtle proof gaps early, and turn raw ideas into kernel-checked Lean 4 results — even on a single home GPU.

## Read this first

- **[Scale the Model, Scale the Harness: Unlocking a 2× Leap in Mathematical Reasoning](https://generativeai.pub/scale-the-model-scale-the-harness-unlocking-a-2-leap-in-mathematical-reasoning-231314ab3ea7)** — published in Generative AI on Medium, Nov 2026.
- **[Climbing Sideways: What 137 Human-Guided Cycles Taught Us About Building AI Harnesses That Discover New Math](https://github.com/dionyziuz/proof_harness/blob/main/docs/articles/climbing-sideways-how-ai-harnesses-discover-new-math.md)** — a computer-science field guide to compiler-verified memory, multi-timescale control loops, lateral pivoting, and human-in-the-loop governance drawn from our Erdős #243 and #263 campaigns.

`proof_harness` wraps any language model in a human-in-the-loop verification loop: every proof step gets checked with real math tools, the loop remembers what worked, and a second pass tries to break the proof before it counts.

Across 300 hard math problems, a 27B model on one home GPU went from 12.7% to 26.7% solved. Muse went 22% to 46.3%. Gemini Flash went 33.7% to 55.3%. The loop fixed 16–33% of the problems each model got wrong on its own.

The takeaway: the verification setup around the model matters as much as the model — and anyone can use it.

## The code

- **[erdos699-palomar](https://github.com/dionyziuz/erdos699-palomar)** — standalone Lean 4 formalization (15 pure-Mathlib theorems, packaged for the Palomar Registry) and manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos699-palomar/blob/main/paper/main.pdf)**) establishing partial results and structural reductions on **Erdős Problem #699** (complete central boundary $2j \le n \le 2j+1$, $j \le 2i$, explicit Farey neighborhoods, full sub-power hierarchy $j \le n^{1-\varepsilon}$, linear/polylogarithmic PNT regimes, and $i = 3$ eliminations up to $128 \mid n$ or strict three-bucket $96 \mid n$ Diophantine splits).
- **[erdos291-palomar](https://github.com/dionyziuz/erdos291-palomar)** — standalone Lean 4 formalization (14 pure-Mathlib theorems, packaged for the Palomar Registry) and manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos291-palomar/blob/main/paper/main.pdf)**) establishing unconditional partial results on **Erdős Problem #291** (base-$p$ digit-sum non-divisibility, multi-prime avoidance, $p$-adic stability, $H_{2^k - 1}$ power-of-two blocks, and harmonic-sum divisibility barriers).
- **[erdos263-palomar](https://github.com/dionyziuz/erdos263-palomar)** — standalone Lean 4 formalization (13 pure-Mathlib theorems, packaged for the Palomar Registry) and manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos263-palomar/blob/main/paper/main.pdf)**) establishing machine-verified partial theorems on **Erdős Problem #263** (all-real harmonic, logarithmic, iterated-log, sub-harmonic rational powers $0 < a/d < 1$, smooth fractional powers, rational floors, and curvature bands).
- **[erdos243-palomar](https://github.com/dionyziuz/erdos243-palomar)** [![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-11-000039.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000039) — standalone Lean 4 formalization (**registered in the Palomar Registry**) and 16-page manuscript (**[Read the PDF](https://github.com/dionyziuz/erdos243-palomar/blob/main/paper/main.pdf)**) with machine-verified discoveries on **Erdős Problem #243**.
- **[proof_harness](https://github.com/dionyziuz/proof_harness)** — the human-in-the-loop proving harness, open source, with all test results and full exploratory Lean archives public so anyone can check them.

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
