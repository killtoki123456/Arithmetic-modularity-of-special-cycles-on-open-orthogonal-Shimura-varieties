# Arithmetic modularity of special cycles on open orthogonal Shimura varieties

**English** · [简体中文](./readme.ch.md)

**Peihan Wu** · Research preprint · [Read the paper (PDF, 47 pages)](./Arithmetic%20modularity%20of%20special%20cycles%20on%20open%20orthogonal%20Shimura%20varieties.pdf)

Can a cycle with no complex points affect the modularity of a generating series?

Consider the negative definite lattice with quadratic form $Q(x,y)=-x^2-9y^2$. Its discriminant is **36**. At Fourier index zero, two nonzero isotropic labels give divisors supported above the prime 3. Each divisor has normalized length **1/4** after pullback to the integral CM point specified in §9. The normalization divides the ordinary length by the absolute ramification index.

Theorem C shows that deleting just these contributions destroys modularity. The length calculation can be read independently of the general modularity argument.

## The general result

Let $L$ be an even lattice of signature $(n,2)$. Fix a level and a primitive embedding as in §1. The paper works on the regular locus of the resulting normalization. It imposes no maximality or discriminant condition on the lattice.

**Theorem A** gives a modular generating series of arithmetic special cycles for $1 \leq r \leq n+1$, of weight $1+n/2$ and dual Weil type. Equation (0.1) expresses it coefficient by coefficient as

```math
\widehat{\Theta}_{L,r}(\tau)
=\sum_{j=1}^{b}\xi_j f_j(\tau)+a(F(\tau)).
```

The arithmetic classes are fixed, the Siegel modular forms in the sum are holomorphic, and the last term comes from a smooth modular family of differential forms. The statement concerns the specified open models. It makes no claim about extension across the singular locus or independence of the embedding.

**Theorem B** bounds the indices needed to choose the fixed classes. For any fixed positive definite imaginary part, they can be taken from coefficients with

```math
T>0,\qquad \det T \leq (2r(n+6))^r.
```

This bound is uniform in the lattice. It does not truncate the smooth term.

## Where to start

| Question | Read |
| --- | --- |
| What exactly do Theorems A–C assert? | Introduction, pp. 1–3, especially p. 2 |
| How do derived intersections and Green currents enter a coefficient? | §§2–3, pp. 11–19 |
| How does the divisor relation retain contributions at bad primes? | §5, Proposition 5.1, p. 24 |
| How does interpolation give the determinant bound before Siegel convergence? | §6.2, Proposition 6.3, p. 35 |
| How are convergence and the smooth family recovered? | §§7–8, pp. 38–44 |
| Why does the zero coefficient matter at discriminant 36? | §9, pp. 44–46, especially §9.4 |

## Background and verification

The paper addresses the open-model assertion in [Bruinier and Zuffetti, Conjecture 6.1](https://arxiv.org/abs/2607.06285v2), extended to arbitrary even lattices. It draws on [Howard and Madapusi’s work on integral models](https://arxiv.org/abs/2211.05108v2) and adapts [Gu’s proof strategy](https://zenodo.org/records/25734624) on the open model. The introduction describes the overlap and the changes to the argument. Arithmetic modularity on a compactification and the arithmetic degree conjecture are outside the scope of this paper.

As disclosed on p. 46, OpenAI’s ChatGPT and Codex were used extensively to develop the mathematical arguments, draft the manuscript and perform preliminary proof checks. These checks do not constitute independent peer review. No claim of a first proof is made.

## Statement L

My name appears here solely to identify me as the person putting this paper forward. I claim no personal academic credit or priority.

The record may describe faithfully how the problem was posed and how the proof was generated, understood, and refined. I respect the recognition people freely give one another, but I do not endorse the institutional allocation of academic credit.

I support the free dissemination and sharing of mathematical knowledge. I have no intention of submitting this paper to an academic journal.

<details>
<summary>声明 L · 中文原文</summary>

本人署名仅作为本文提出者的标识，不主张任何个人学术功劳或优先权。

问题的提出、证明的生成、理解与完善均可如实记录。本人尊重人与人之间自发的认可，但不认同制度性的学术功劳分配。

本人支持数学知识的自由传播与共享，无意将本文投稿至学术期刊。

</details>
