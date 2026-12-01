# Liouville Equation

This repository hosts AI-assisted research manuscripts on entire solutions of the Liouville equation

$$
-\Delta u = e^{2u}\quad\text{in }\mathbb{R}^n .
$$

Together the drafts address the quasiconcave classification in dimensions up to ten and the failure of that classification from dimension eleven onward. The first manuscript proves that every quasiconcave entire solution in $1\le n\le 10$ is radial in a linear subspace and constant in its orthogonal complement. The second constructs a nonradial entire solution in dimension eleven with convex superlevel sets, showing that the classification in dimensions at most ten fails in dimension eleven and, by constant extension, in every dimension $n\ge 11$. The two manuscripts thus describe the sharp dimension threshold for the quasiconcave Liouville classification.

**Draft status:** All manuscripts present candidate proofs. The team is continuing to verify every argument. The summaries below describe the statements and proofs as currently drafted.

* * *

## Manuscripts

### 1. Quasiconcave entire solutions of the Liouville equation in dimensions at most ten

**[Read the PDF](https://github.com/mingfeng87/Liouville-Equation/blob/main/quasiconcave_liouville_up_to_10.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | $1 \le n \le 10$ |
| **Type** | Classification of quasiconcave entire solutions |
| **Length** | 79 pages |

The manuscript classifies all quasiconcave entire solutions of

$$
-\Delta u = e^{2u}
$$

in $\mathbb{R}^n$ for $1\le n\le 10$ (Theorem 1.1). Every such solution has the form

$$
u(x)=\log\lambda+U_k\bigl(\lambda |P_E(x-p)|\bigr),
$$

where $1\le k\le n$, $E\subset\mathbb{R}^n$ is a $k$-dimensional linear subspace, $p\in\mathbb{R}^n$, $\lambda>0$, and $U_k$ is the normalized radial solution.

No upper bound, attained maximum, decay estimate, or energy bound is assumed. In the proper case $3\le n\le 10$, the solution is radial about a point, and the paper establishes uniform logarithmic asymptotics and a limit for the rescaled source mass (Corollary 1.2). The proof also contains an angular rigidity theorem for logarithmically homogeneous quasiconcave solutions in every dimension $n\ge 4$ (Theorem 1.3) and a decay criterion for radial symmetry in dimensions at least four (Theorem 1.4).

The draft status note states that the candidate proof was obtained on November 15, 2026, through extensive dialogue-based training with AI.

* * *

### 2. A nonradial entire solution of the Liouville equation with convex superlevel sets in dimension eleven

**[Read the PDF](https://github.com/mingfeng87/Liouville-Equation/blob/main/counterexample_dimension_eleven.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 11 (and $n\ge 11$ by constant extension) |
| **Type** | Nonradial entire solution with convex superlevel sets |
| **Length** | 52 pages |

The manuscript constructs a smooth solution of

$$
-\Delta u = e^{2u}
$$

on

$$
\mathbb{R}^{11}=\mathbb{R}^{10}_y\times\mathbb{R}_z,
$$

radial in $y$ and even in $z$, such that

$$
D^2(e^{-3u})
$$

is positive definite everywhere (Theorem 1.1). Consequently all superlevel sets of $u$ are convex.

The solution satisfies two distinct asymptotic rates—$e^{-u}$ is comparable to $|y|$ along transverse rays and to $|z|^{1/2}(\log |z|)^{1/4}$ along the remaining axis—which rule out radial symmetry about every point. Moreover $u\to-\infty$ at infinity, so the solution cannot depend only on the projection onto a proper subspace. It therefore admits no representation of the form above for any $1\le k\le 11$ (Corollary 1.2).

Extending the solution constantly in additional variables yields a counterexample to the radial classification in every dimension $n\ge 11$ (Corollary 1.3).

The draft status note states that the candidate proof was obtained on November 30, 2026, through extensive dialogue-based training with AI.

* * *

## Citing a manuscript

Use the full manuscript title and the date printed in the PDF, use M. Zhao et al. as the author of PDF files. Include the [repository URL](https://github.com/mingfeng87/Liouville-Equation) and the commit hash or a commit-specific PDF link for the version consulted, so that the cited draft can be identified after revisions.

* * *

## Repository structure

| File | Description |
|---|---|
| [`quasiconcave_liouville_up_to_10.pdf`](https://github.com/mingfeng87/Liouville-Equation/blob/main/quasiconcave_liouville_up_to_10.pdf) | 79 pages; dimensions $1\le n\le 10$; quasiconcave classification, angular rigidity, decay criterion |
| [`counterexample_dimension_eleven.pdf`](https://github.com/mingfeng87/Liouville-Equation/blob/main/counterexample_dimension_eleven.pdf) | 52 pages; dimension 11; nonradial solution, convex superlevel sets, extension to $n\ge 11$ |

* * *

## Keywords

Liouville equation; quasiconcave entire solutions; radial symmetry; convex superlevel sets; dimension threshold; logarithmic asymptotics; angular rigidity; nonradial entire solution; constant extension.
