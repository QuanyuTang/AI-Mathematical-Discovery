# AI-assisted mathematical discovery

**Quanyu Tang** · PhD student in mathematics, University of Science and Technology of China

I work on open problems in number theory, combinatorics and spectral geometry. I use AI to explore proofs and search for counterexamples. A recurring question in my work is how to tell which parts of a model’s argument survive mathematical scrutiny.

[Two-page research brief (PDF)](Research.pdf) · [Google Scholar](https://scholar.google.com/citations?user=tnUXWJoAAAAJ) · [ORCID](https://orcid.org/0009-0007-6731-9664) · [2026 Justin Sun Prize](https://www.hejustinsun.com/prize/laureates)

## When the formal proof changed the paper

**Erdős #650 · Matching integers to distinct multiples**  
With Wouter van Doorn and Yanyang Li

ChatGPT proposed a strategy for the lower bound. After Aristotle produced a Lean proof, we noticed a gap in the original draft. We read the formal proof to see how it had succeeded. Aristotle had changed a map in Case 2, and we used that construction in Section 4 of the paper.

Here is a small example of the gap. Take the integers strictly between 10 and 20 and reserve the midpoint 15 for the largest input, 5. For each remaining input we need a pair of its multiples, one on each side of 15. Distinct inputs must give distinct pairs.

| Input | Draft rule | If we simply skip 15 | Corrected rule |
| --- | --- | --- | --- |
| 1 | (14, **15**) | (14, 16) | **(13, 17)** |
| 2 | (14, 16) | (14, 16) | (14, 16) |

The draft uses the reserved midpoint. The obvious fix makes two inputs collide. The corrected map moves both coordinates for input 1. The general proof checks that every pair lies in the required range and that no two inputs collide.

[Original draft](https://github.com/QuanyuTang/erdos-problem-650/blob/main/650_lowerbound_v1.pdf) · [Gap note](https://github.com/QuanyuTang/erdos-problem-650/blob/main/gap_in_previous_proof.pdf) · [Lean definitions and proof](https://github.com/Woett/Lean-files/blob/main/ErdosProblem650.lean#L834-L895) · [Paper, §§4–5](https://arxiv.org/pdf/2603.28636#page=6)

## From a lower bound to a new question

**Erdős #451 · Consecutive integers free of certain prime factors**  
With Wouter van Doorn · Published online in the [*Journal of Number Theory* 294 (2027), 248–255](https://doi.org/10.1016/j.jnt.2026.10.006)

Let $n_k$ be the least integer $n>2k$ for which none of $n-k,\ldots,n-1$ has a prime factor strictly between $k$ and $2k$. We proved that, for all sufficiently large $k$,

$$
n_k > \exp\left(\frac{(\log k)^2}{20\log\log k}\right).
$$

ChatGPT 5.5 Pro suggested the key use of Konyagin’s method. We wrote the paper independently. Aristotle produced the Lean formalizations, which rely on an external theorem about primes in short intervals.

**Can we prove that $\log n_k=o(k)$?** Taking the product of all primes in the interval gives an exponential upper bound for large $k$. The density of admissible residues suggests a much earlier first occurrence. The difficulty is to locate even one admissible integer far below that full period.

[Heuristic and computations](https://github.com/QuanyuTang/Notes-on-Erdos-Problem-451/blob/main/Notes_on_Erdos_Problem_451_Density_and_Heuristics.pdf) · [Model draft and Lean files](https://github.com/Woett/ChatGPT-s-note-on-Erdos451) · [Paper and AI disclosure](https://arxiv.org/abs/2606.19863)

## Other selected results

| Result | How AI contributed | Record |
| --- | --- | --- |
| **Ashbaugh–Benguria conjecture** · With Yixin He and Yanyang Li, we proved that among bounded Lipschitz domains of fixed volume, the ball uniquely minimizes the reciprocal sum of the first $m$ nonzero Neumann eigenvalues in dimension $m$. | ChatGPT helped shape the argument in Section 2. We independently checked the proof and references. | [*Geometric and Functional Analysis* 36, 1735–1747 (2026)](https://doi.org/10.1007/s00039-026-00762-0) |
| **Erdős #1217** · In joint work with Boris Alexeev, Kevin Barreto, Yanyang Li, Jared Duker Lichtman, Liam Price, Jibran Iqbal Shah and Terence Tao, we proved the divisibility-chain conjecture (Theorem 1.6). | A GPT-5.4 Pro run produced the initial proof of this theorem. The paper describes the roles of the models and authors separately. | [Alexeev et al., preprint](https://arxiv.org/abs/2605.00301) |
| **Strict Neumann Pólya inequality** · With Zuoqin Wang, for bounded simply connected planar Lipschitz domains. | ChatGPT assisted with technical arguments. Aristotle and Codex helped formalize the main theorem in Lean 4. | [Preprint](https://arxiv.org/abs/2612.14211) · [Lean source and audit](https://github.com/QuanyuTang/polya-neumann-simply-connected-formalization-Palomar-version-v2) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-10-09-000007&version=1) |
| **Product form of the Lang–Waldschmidt conjecture** · With Lei Wu and Shenhao Xu, we give an explicit counterexample using eight pairs of integer polynomials. | GPT-6.2 Sol found the counterexample. Codex and Doubao assisted with the Lean 4 formalization of the main theorem and counterexample. | [Hexagon preprint and AI disclosure](https://hexagonmath.org/2612.01271v1) |

*Selected public work as of December 2026. The linked papers and proof repositories specify the statements, assumptions and verification scope for each result.*
