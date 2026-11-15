---
title: "Sequences and limits"
description: "Convergence and the ε–N definition, divergence to ±∞, monotone and bounded sequences, subsequences, and the Bolzano–Weierstrass theorem: the definitions behind Tool 06."
date: 2026-11-15
order: 6
---

This note collects the definitions and results used in [Tool 06](../../sequences_limits.html). It builds on [note 05](../05-real-numbers/), which defines absolute value, bounds, the supremum and the completeness axiom, and on [note 01](../01-logic/), whose rules for negating quantified statements are used throughout.

## Sequences

A *sequence* of real numbers is a function $a : \mathbb{N} \to \mathbb{R}$. We write $a_n$ for $a(n)$, call it the $n$th *term*, and write the sequence as $(a_n)$ or $(a_n)_{n \ge 1}$. As in note 05, $\mathbb{N} = \{1, 2, 3, \ldots\}$, so the first term is $a_1$.

A sequence is not the same as the set of its terms. The sequence $(a_n)$ lists the values $a_1, a_2, a_3, \ldots$ in order, and a value may occur many times. The set $\{a_n : n \in \mathbb{N}\}$ records only which values occur. The constant sequence $5, 5, 5, \ldots$ has infinitely many terms, but the set of its terms is $\{5\}$.

## Convergence

Let $(a_n)$ be a sequence and $L$ a real number. We say that $(a_n)$ *converges to* $L$, and write $a_n \to L$ or $\lim_{n \to \infty} a_n = L$, if

$$
\text{for every } \varepsilon > 0 \text{ there is } N \in \mathbb{N} \text{ such that } \lvert a_n - L \rvert < \varepsilon \text{ for every } n \ge N .
$$

In words: however narrow the band $(L - \varepsilon, L + \varepsilon)$, every term from some index on lies inside it. The index $N$ may depend on $\varepsilon$, and usually does. A sequence *converges* if it converges to some real number, and *diverges* otherwise.

**Valid values of $N$.** Fix $\varepsilon > 0$. Call $N$ *valid* for $\varepsilon$ if $\lvert a_n - L \rvert < \varepsilon$ for every $n \ge N$. If $N$ is valid for $\varepsilon$, then so is every larger $N$, and $N$ is also valid for every larger $\varepsilon$. So there is no single correct $N$: whenever a valid $N$ exists, there is a least one, and every natural number above it is also valid.

To prove convergence, one gives a *rule* that produces a valid $N$ for each $\varepsilon > 0$. For example, if $a_n = 3 + 2/n$, then $\lvert a_n - 3 \rvert = 2/n$, which is less than $\varepsilon$ exactly when $n > 2/\varepsilon$. So any $N > 2/\varepsilon$ is valid, and $a_n \to 3$.

**Negation.** By the rules of note 01, $(a_n)$ does *not* converge to $L$ if and only if

$$
\text{there is } \varepsilon > 0 \text{ such that for every } N \in \mathbb{N} \text{ there is } n \ge N \text{ with } \lvert a_n - L \rvert \ge \varepsilon .
$$

That is, for some $\varepsilon$, infinitely many terms lie outside the band.

**What finitely many checks can show.** As with the supremum test in note 05, the definition is a statement about *every* $\varepsilon > 0$, and each statement about $\varepsilon$ concerns *every* $n \ge N$. A single $\varepsilon$ for which no $N$ is valid refutes $a_n \to L$. Checking finitely many values of $\varepsilon$, or looking at finitely many terms on a plot, can never establish it. The plots in Tool 06 show only finitely many terms, and the questions always concern the whole sequence.

**The triangle inequality.** For all real numbers $x$ and $y$,

$$
\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert .
$$

It follows from the case analysis of note 05 (consider the signs of $x$, $y$ and $x + y$). Most estimates of $\lvert a_n - L \rvert$ use it.

**Uniqueness of the limit.** A sequence converges to at most one real number, which justifies writing $\lim_{n \to \infty} a_n$. Here is why. Suppose that $a_n \to L$ and $a_n \to L'$ with $L \ne L'$, and let $\varepsilon = \lvert L - L' \rvert / 2$. Since $a_n \to L$, there is $N_1$ with $\lvert a_n - L \rvert < \varepsilon$ for every $n \ge N_1$. Since $a_n \to L'$, there is $N_2$ with $\lvert a_n - L' \rvert < \varepsilon$ for every $n \ge N_2$. For $n = \max\{N_1, N_2\}$,

$$
\lvert L - L' \rvert \le \lvert L - a_n \rvert + \lvert a_n - L' \rvert < \varepsilon + \varepsilon = \lvert L - L' \rvert ,
$$

which is impossible.

## Divergence to $\pm\infty$

We say that $(a_n)$ *diverges to* $+\infty$, and write $a_n \to +\infty$, if

$$
\text{for every } M \in \mathbb{R} \text{ there is } N \in \mathbb{N} \text{ such that } a_n > M \text{ for every } n \ge N .
$$

Similarly, $a_n \to -\infty$ if for every $M$ there is $N$ with $a_n < M$ for every $n \ge N$.

A sequence that diverges to $+\infty$ does not converge: $+\infty$ is not a real number (note 05), and the notation $a_n \to +\infty$ records a particular way of diverging. So every sequence does exactly one of the following:

| Behaviour | Meaning |
|:--|:--|
| converges to $L$ | $a_n \to L$ for a real number $L$ |
| diverges to $+\infty$ | $a_n \to +\infty$ |
| diverges to $-\infty$ | $a_n \to -\infty$ |
| diverges, but not to $\pm\infty$ | none of the above |

## Bounded sequences

A sequence $(a_n)$ is *bounded above*, *bounded below* or *bounded* if the set $\{a_n : n \in \mathbb{N}\}$ is, in the sense of note 05. Equivalently, $(a_n)$ is bounded if there is a real number $B$ with $\lvert a_n \rvert \le B$ for every $n$.

## Monotone sequences

| Term | Condition, for every $n \in \mathbb{N}$ |
|:--|:--|
| increasing | $a_{n+1} \ge a_n$ |
| strictly increasing | $a_{n+1} > a_n$ |
| decreasing | $a_{n+1} \le a_n$ |
| strictly decreasing | $a_{n+1} < a_n$ |

A sequence is *monotone* if it is increasing or decreasing. A constant sequence is both.

Texts differ here. Some use “increasing” for what we call strictly increasing, and “non-decreasing” for what we call increasing. When reading other sources, check their convention.

**Eventually.** A property holds *eventually*, or *from some index on*, if there is $N$ such that it holds for the sequence $(a_n)_{n \ge N}$, obtained by deleting the first $N - 1$ terms. So $(a_n)$ is *eventually increasing* if there is $N$ with $a_{n+1} \ge a_n$ for every $n \ge N$, and *eventually monotone* if it is eventually increasing or eventually decreasing. The definition of convergence has the same shape: $a_n \to L$ says that, for each $\varepsilon > 0$, the terms are eventually within $\varepsilon$ of $L$.

## The monotone convergence theorem

**Theorem.** If $(a_n)$ is increasing and bounded above, then it converges, and

$$
\lim_{n \to \infty} a_n = \sup\, \{a_n : n \in \mathbb{N}\} .
$$

If $(a_n)$ is decreasing and bounded below, then it converges to $\inf\, \{a_n : n \in \mathbb{N}\}$.

Here is why, for the increasing case. The set of terms is nonempty and bounded above, so by completeness it has a supremum $s$. Let $\varepsilon > 0$. By the test for the supremum in note 05, some term $a_N$ satisfies $a_N > s - \varepsilon$. For every $n \ge N$, the sequence is increasing and $s$ is an upper bound, so

$$
s - \varepsilon < a_N \le a_n \le s ,
$$

and hence $\lvert a_n - s \rvert < \varepsilon$. So $a_n \to s$.

Whether a sequence converges, and to what, depends only on its terms from some index on. So the theorem applies equally to a sequence that is eventually monotone and bounded.

## Subsequences

Let $n_1 < n_2 < n_3 < \cdots$ be a strictly increasing sequence of natural numbers. The sequence

$$
a_{n_1}, \; a_{n_2}, \; a_{n_3}, \; \ldots
$$

is a *subsequence* of $(a_n)$, written $(a_{n_k})_{k \ge 1}$. Its $k$th term is $a_{n_k}$. In the language of note 02, a subsequence is the composite $a \circ \nu$ of the sequence $a : \mathbb{N} \to \mathbb{R}$ with a strictly increasing function $\nu : \mathbb{N} \to \mathbb{N}$, where $\nu(k) = n_k$.

Two indices are now in play. The index $k$ counts terms of the subsequence, and $n_k$ says which term of the original sequence is taken $k$th. The condition $n_1 < n_2 < \cdots$ is part of the definition: terms are taken in their original order, and none is taken twice. By induction, $n_k \ge k$ for every $k$.

A real number $x$ is a *subsequential limit* of $(a_n)$ if some subsequence of $(a_n)$ converges to $x$.

## The Bolzano–Weierstrass theorem

**Theorem (Bolzano–Weierstrass).** Every bounded sequence of real numbers has a convergent subsequence.

The proof below is the *bisection proof*, and the bisection game in Tool 06 asks you to carry it out. It uses one more phrase. An interval $I$ *contains infinitely many terms* of $(a_n)$ if $a_n \in I$ for infinitely many indices $n$. This counts indices, not values: if $a_n = 5$ for every $n$, then every interval containing $5$ contains infinitely many terms.

**The bisection proof.** Let $(a_n)$ be bounded, and choose a closed interval $[c_0, d_0]$ that contains every term.

1. *Halve and keep.* Split $[c_0, d_0]$ at its midpoint into two closed halves. The interval contains $a_n$ for infinitely many $n$, and each such $a_n$ lies in at least one half, so at least one half contains infinitely many terms. Call such a half $[c_1, d_1]$. If both halves qualify, either may be chosen.
2. *Repeat.* Applying step 1 to $[c_1, d_1]$, then to $[c_2, d_2]$, and so on, gives intervals
   $$
   [c_0, d_0] \supseteq [c_1, d_1] \supseteq [c_2, d_2] \supseteq \cdots, \qquad d_j - c_j = \frac{d_0 - c_0}{2^j},
   $$
   each of which contains infinitely many terms.
3. *Pick the subsequence.* Choose $n_1$ with $a_{n_1} \in [c_1, d_1]$. Having chosen $n_{j-1}$, choose $n_j > n_{j-1}$ with $a_{n_j} \in [c_j, d_j]$. This is possible because $[c_j, d_j]$ contains $a_n$ for infinitely many $n$, and so for some $n$ larger than $n_{j-1}$.
4. *Find the limit.* The left endpoints $c_1 \le c_2 \le \cdots$ form an increasing sequence bounded above by $d_0$. By the monotone convergence theorem, they converge, to $x = \sup_j c_j$ say. Then $c_j \le x$ for every $j$. Also $x \le d_j$ for every $j$, because $d_j$ is an upper bound of every $c_i$. Indeed, $c_i \le c_j \le d_j$ when $i \le j$, and $c_i \le d_i \le d_j$ when $i > j$. So both $x$ and $a_{n_j}$ lie in $[c_j, d_j]$, and
   $$
   \lvert a_{n_j} - x \rvert \le d_j - c_j = \frac{d_0 - c_0}{2^j} \to 0 .
   $$
   Hence $a_{n_j} \to x$.

Completeness enters at step 4, through the monotone convergence theorem. The other steps do not use it. Whether the theorem survives when $\mathbb{R}$ is replaced by $\mathbb{Q}$ is one of the questions in the last exercise set of [Tool 06](../../sequences_limits.html).
