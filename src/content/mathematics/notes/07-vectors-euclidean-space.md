---
title: "Vectors and Euclidean space"
description: "Points and vectors in ℝᵈ, addition and scalar multiplication, length and distance, the axioms of a distance, sequences of vectors, the Bolzano–Weierstrass theorem in ℝᵈ, and open balls: the definitions behind Tool 07."
date: 2026-12-23
order: 7
---

This note collects the definitions and results used in [Tool 07](../../euclidean_space.html). It builds on [note 06](../06-sequences-limits/), whose definitions of convergence, boundedness and subsequences it extends from numbers to vectors.

## Points and vectors

For a positive integer $d$,

$$
\mathbb{R}^d = \{(x_1, \ldots, x_d) : x_i \in \mathbb{R} \text{ for every } i\}.
$$

An element $x = (x_1, \ldots, x_d)$ is an ordered list of $d$ real numbers, its *coordinates*. So $\mathbb{R}^1$ is the real line, $\mathbb{R}^2$ the plane and $\mathbb{R}^3$ ordinary three-dimensional space. In economics, $x \in \mathbb{R}^d$ may be a bundle of $d$ commodities, with $x_i$ units of good $i$. The element $(0, \ldots, 0)$ is the *origin*, often written $0$.

The same list can play two roles. We call $x$ a *point* when it locates a position, and a *vector* when it describes a displacement or a list of quantities. A vector is drawn as an arrow, from the origin to the point $x$ or from any point to its translate by $x$.

**Equality.** Two elements of $\mathbb{R}^d$ are equal if and only if they agree in every coordinate: $x = y$ means $x_i = y_i$ for $i = 1, \ldots, d$. The order of the coordinates matters: $(2, 5) \neq (5, 2)$. An equation between vectors of $\mathbb{R}^d$ is therefore $d$ equations between numbers.

## Operations

For $x, y \in \mathbb{R}^d$ and $t \in \mathbb{R}$,

$$
\begin{aligned}
x + y &= (x_1 + y_1, \ldots, x_d + y_d), \\
t x &= (t x_1, \ldots, t x_d), \\
x - y &= x + (-1) y .
\end{aligned}
$$

Both operations act coordinate by coordinate, so they obey the rules of arithmetic for numbers: for example $x + y = y + x$, $(x + y) + z = x + (y + z)$, $t(x + y) = tx + ty$, $x + 0 = x$ and $x - x = 0$. Vector equations are solved with these rules, as equations between numbers are.

The difference $y - x$ is the *displacement* from the point $x$ to the point $y$: the vector that, added to $x$, gives $y$.

## Length and distance

The *Euclidean length*, or *norm*, of $x \in \mathbb{R}^d$ is

$$
\lVert x \rVert = \sqrt{x_1^2 + \cdots + x_d^2} .
$$

In $\mathbb{R}^2$ this is Pythagoras' theorem: $\lVert (3, 4) \rVert = \sqrt{9 + 16} = 5$. The *Euclidean distance* between $x$ and $y$ is

$$
\lVert x - y \rVert = \lVert y - x \rVert = \sqrt{\textstyle\sum_{i=1}^{d} (x_i - y_i)^2} .
$$

**Properties of length.** For every $x \in \mathbb{R}^d$ and $t \in \mathbb{R}$:

1. $\lVert x \rVert \ge 0$;
2. $\lVert x \rVert = 0$ if and only if $x = 0$;
3. $\lVert t x \rVert = \lvert t \rvert\, \lVert x \rVert$.

For (3), $\lVert t x \rVert = \sqrt{t^2 x_1^2 + \cdots + t^2 x_d^2} = \lvert t \rvert \sqrt{x_1^2 + \cdots + x_d^2}$. If $x \neq 0$, then by (3) the vector $x / \lVert x \rVert$ has length $1$. It is the *unit vector* in the direction of $x$.

**The triangle inequality.** For all $x, y, z \in \mathbb{R}^d$,

$$
\lVert x - z \rVert \le \lVert x - y \rVert + \lVert y - z \rVert .
$$

Going directly from $x$ to $z$ is never longer than going via $y$. Equivalently, $\lVert u + v \rVert \le \lVert u \rVert + \lVert v \rVert$ for all $u, v$ (put $u = x - y$ and $v = y - z$).

Here is why. Write $u \cdot v = u_1 v_1 + \cdots + u_d v_d$, so that $u \cdot u = \lVert u \rVert^2$. For every real $t$,

$$
0 \le \lVert u + t v \rVert^2 = \lVert u \rVert^2 + 2t\,(u \cdot v) + t^2 \lVert v \rVert^2 .
$$

If $v \neq 0$, a quadratic in $t$ that is never negative has discriminant at most $0$, so $(u \cdot v)^2 \le \lVert u \rVert^2 \lVert v \rVert^2$. This is the *Cauchy–Schwarz inequality* $\lvert u \cdot v \rvert \le \lVert u \rVert\, \lVert v \rVert$, and it holds trivially if $v = 0$. Then

$$
\begin{aligned}
\lVert u + v \rVert^2 &= \lVert u \rVert^2 + 2\,(u \cdot v) + \lVert v \rVert^2 \\
&\le \lVert u \rVert^2 + 2 \lVert u \rVert\, \lVert v \rVert + \lVert v \rVert^2 \\
&= (\lVert u \rVert + \lVert v \rVert)^2 .
\end{aligned}
$$

**Length and coordinates.** For all $x, y \in \mathbb{R}^d$ and each coordinate $i$,

$$
\lvert x_i - y_i \rvert \le \lVert x - y \rVert \le \sqrt{d}\, \max_{j} \lvert x_j - y_j \rvert .
$$

The first inequality holds because $(x_i - y_i)^2$ is one of the nonnegative terms in the sum under the root. The second holds because each of the $d$ terms is at most $\max_j (x_j - y_j)^2$. So two points are close exactly when all their coordinates are close, and the factor $\sqrt{d}$ measures how much the distance can exceed the largest coordinate difference.

## Distance as a general notion

A *distance*, or *metric*, on a set $X$ is a function $d : X \times X \to \mathbb{R}$ such that, for all $x, y, z \in X$:

| Condition | Statement |
|:--|:--|
| nonnegativity | $d(x, y) \ge 0$ |
| identity | $d(x, y) = 0$ if and only if $x = y$ |
| symmetry | $d(x, y) = d(y, x)$ |
| triangle inequality | $d(x, y) \le d(x, z) + d(z, y)$ |

A *metric space* $(X, d)$ is a set together with a distance on it. Some texts write $d : X \times X \to \mathbb{R}_+$ and list only the last three conditions. There $\mathbb{R}_+ = [0, \infty)$ includes $0$, since $d(x, x) = 0$, so nonnegativity is built into the codomain. Tool 07 lists it separately, so that each condition can be tested on its own.

By the properties of length and the triangle inequality above, $d(x, y) = \lVert x - y \rVert$ is a distance on $\mathbb{R}^d$. It is not the only one. To show that a proposed $d$ is *not* a distance, one counterexample to one condition is enough. The Metric axioms exercises of Tool 07 ask for such counterexamples, and check them by evaluation.

## Sequences in $\mathbb{R}^d$

A *sequence* in $\mathbb{R}^d$ assigns a vector $x_n \in \mathbb{R}^d$ to each $n \in \mathbb{N}$. Its coordinates are written $x_n = (x_{n,1}, \ldots, x_{n,d})$, so $(x_{n,i})_{n \ge 1}$ is a sequence of real numbers for each $i$.

**Convergence.** The sequence $(x_n)$ *converges* to $a \in \mathbb{R}^d$, written $x_n \to a$, if

$$
\text{for every } \varepsilon > 0 \text{ there is } N \in \mathbb{N} \text{ such that } \lVert x_n - a \rVert < \varepsilon \text{ for every } n \ge N .
$$

This is the definition of note 06 with the absolute value replaced by Euclidean length, and its remarks carry over: valid values of $N$, rules that give a valid $N$ for every $\varepsilon$, and the negation. The proof that a limit is unique is the same as in note 06, using the triangle inequality in $\mathbb{R}^d$.

**Coordinatewise convergence.** $x_n \to a$ if and only if $x_{n,i} \to a_i$ for every $i = 1, \ldots, d$.

Here is why. If $x_n \to a$, then $\lvert x_{n,i} - a_i \rvert \le \lVert x_n - a \rVert$, so an $N$ that is valid for $\varepsilon$ in $\mathbb{R}^d$ is valid for $\varepsilon$ in each coordinate. Conversely, suppose every coordinate converges, and let $\varepsilon > 0$. For each $i$, choose $N_i$ with $\lvert x_{n,i} - a_i \rvert < \varepsilon / \sqrt{d}$ for every $n \ge N_i$, and let $N = \max\{N_1, \ldots, N_d\}$. For $n \ge N$,

$$
\lVert x_n - a \rVert = \sqrt{\textstyle\sum_{i=1}^{d} (x_{n,i} - a_i)^2} < \sqrt{d \cdot \varepsilon^2 / d} = \varepsilon .
$$

**Bounded sequences.** A set $A \subseteq \mathbb{R}^d$ is *bounded* if there is $M > 0$ with $\lVert x \rVert \le M$ for every $x \in A$. A sequence $(x_n)$ is bounded if the set $\{x_n : n \in \mathbb{N}\}$ of its terms is. By the inequalities between length and coordinates, $(x_n)$ is bounded if and only if each coordinate sequence $(x_{n,i})$ is bounded.

**Every convergent sequence is bounded.** Suppose $x_n \to a$. With $\varepsilon = 1$ there is $N$ such that $\lVert x_n - a \rVert < 1$ for $n \ge N$, and then $\lVert x_n \rVert \le \lVert x_n - a \rVert + \lVert a \rVert < \lVert a \rVert + 1$ by the triangle inequality. So every term satisfies $\lVert x_n \rVert \le M$, where $M$ is the largest of $\lVert x_1 \rVert, \ldots, \lVert x_{N-1} \rVert$ and $\lVert a \rVert + 1$.

## Subsequences

As in note 06, for natural numbers $n_1 < n_2 < n_3 < \cdots$, the sequence $(x_{n_k})_{k \ge 1}$ is a *subsequence* of $(x_n)$. A point $a$ is a *subsequential limit* of $(x_n)$ if some subsequence converges to $a$.

**A subsequence of a convergent sequence converges to the same limit.** Suppose $x_n \to a$, and let $\varepsilon > 0$. Choose $N$ with $\lVert x_n - a \rVert < \varepsilon$ for every $n \ge N$. Since $n_k \ge k$ for every $k$, every $k \ge N$ has $n_k \ge N$, and so $\lVert x_{n_k} - a \rVert < \varepsilon$.

## The Bolzano–Weierstrass theorem in $\mathbb{R}^d$

**Theorem (Bolzano–Weierstrass).** Every bounded sequence in $\mathbb{R}^d$ has a convergent subsequence.

For $d = 1$ this is the theorem of note 06. The proof for $d \ge 2$ extracts subsequences *successively*, one coordinate at a time. Here it is for $d = 2$, which is the case played in Tool 07.

**The successive-extraction proof.** Let $(x_n)$ be bounded in $\mathbb{R}^2$, with $\lVert x_n \rVert \le M$ for every $n$.

1. *First coordinate.* Since $\lvert x_{n,1} \rvert \le \lVert x_n \rVert \le M$, the real sequence $(x_{n,1})$ is bounded. By the theorem in $\mathbb{R}$, it has a convergent subsequence: there are $n_1 < n_2 < \cdots$ with $x_{n_k, 1} \to a_1$.
2. *Second coordinate, inside the first subsequence.* The real sequence $(x_{n_k, 2})_{k \ge 1}$ is bounded by $M$ too, so it has a convergent subsequence: there are $k_1 < k_2 < \cdots$ with $x_{n_{k_j}, 2} \to a_2$.
3. *Both coordinates.* The indices $n_{k_1} < n_{k_2} < \cdots$ increase strictly, so $(x_{n_{k_j}})_{j \ge 1}$ is a subsequence of $(x_n)$. Its second coordinate converges to $a_2$ by step 2. Its first coordinate converges to $a_1$, because $(x_{n_{k_j}, 1})_{j \ge 1}$ is a subsequence of $(x_{n_k, 1})_{k \ge 1}$, which converges to $a_1$.
4. *Conclusion.* By coordinatewise convergence, $x_{n_{k_j}} \to (a_1, a_2)$.

Step 2 cannot be skipped. A subsequence chosen to make the first coordinate converge may leave the second coordinate without a limit, and the second extraction repairs this. For $d$ coordinates, the same step is repeated $d$ times.

## Open balls

For $a \in \mathbb{R}^d$ and $r > 0$, the *open ball* of radius $r$ centred at $a$ is

$$
B_r(a) = \{x \in \mathbb{R}^d : \lVert x - a \rVert < r\} ,
$$

the set of points at distance *strictly* less than $r$ from $a$. Every ball contains its centre, since $\lVert a - a \rVert = 0 < r$. The points at distance exactly $r$ do not belong to the ball.

In $\mathbb{R}$, where $\lVert x - a \rVert = \lvert x - a \rvert$, the ball is the open interval $B_r(a) = (a - r, a + r)$. In $\mathbb{R}^2$ it is the open disk of radius $r$ around $a$, without its boundary circle; in $\mathbb{R}^3$, the inside of a sphere.

The same definition works for any distance $d$ on a set $X$: $B_r(a) = \{x \in X : d(x, a) < r\}$. The shape of a ball depends on the distance, and the last Open balls exercise of Tool 07 compares three of them.

The next chapter calls a set *open* if a sufficiently small open ball around each of its points stays inside the set. The triangle inequality is the main tool for checking this, and the Open balls exercises of Tool 07 prepare for it.
