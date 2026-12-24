---
title: "Open and closed sets"
description: "Open sets, complements and closed sets, sets that are both or neither, unions and intersections, the sequential characterisation of closed sets, and closed balls: the definitions behind Tool 08."
date: 2026-12-24
order: 8
---

This note collects the definitions and results used in [Tool 08](../../open_closed_sets.html). It builds on [note 07](../07-vectors-euclidean-space/), which defines the Euclidean distance, open balls and convergence in $\mathbb{R}^d$, and on [note 01](../01-logic/), whose rules for negating quantified statements are used throughout.

## Open balls, again

For $a \in \mathbb{R}^d$ and $r > 0$, the open ball of radius $r$ around $a$ is

$$
B_r(a) = \{x \in \mathbb{R}^d : \lVert x - a \rVert < r\} .
$$

On the real line, $B_r(a) = (a - r, a + r)$; for example, $B_1(2) = (1, 3)$. In the plane, $B_2((0, 0)) = \{(x_1, x_2) : x_1^2 + x_2^2 < 4\}$, the disk without its boundary circle.

## Open sets

A set $A \subseteq \mathbb{R}^d$ is *open* if

$$
\forall a \in A, \ \exists r > 0 : \ B_r(a) \subseteq A .
$$

In words: around every point of $A$ there is a ball, perhaps very small, that lies entirely in $A$. Written out in full,

$$
\begin{aligned}
&\forall a \in A, \ \exists r > 0, \ \forall x \in \mathbb{R}^d : \\
&\qquad \lVert x - a \rVert < r \implies x \in A .
\end{aligned}
$$

The order of the quantifiers matters. Every point of $A$ must be checked, and the radius $r$ may depend on the point $a$. One fixed radius need not work for all points.

**When a set is not open.** By the rules of note 01, $A$ is *not* open if and only if

$$
\exists a \in A \ \text{such that} \ \forall r > 0, \ B_r(a) \not\subseteq A ,
$$

that is, there is a point of $A$ every ball around which contains points outside $A$. One such point is enough to show that $A$ is not open. The Open or closed? exercises of Tool 08 ask for one.

**Example: $(0, 1)$ is open.** Let $a \in (0, 1)$, so that $a > 0$ and $1 - a > 0$, and put $r = \tfrac12 \min\{a, 1 - a\} > 0$. If $\lvert x - a \rvert < r$, then

$$
0 < a - r < x < a + r < 1 ,
$$

so $B_r(a) \subseteq (0, 1)$. Since $a$ was arbitrary, $(0, 1)$ is open. The radius shrinks as $a$ approaches either endpoint.

**Example: $[0, 1]$ is not open.** The point $0$ belongs to $[0, 1]$. For any $r > 0$, the point $x = -r/2$ satisfies $\lvert x - 0 \rvert = r/2 < r$, but $x \notin [0, 1]$. So no ball around $0$ lies in $[0, 1]$.

**Every open ball is an open set.** Let $R > 0$ and $x \in B_R(a)$. There is room left: $r = R - \lVert x - a \rVert > 0$. If $\lVert y - x \rVert < r$, the triangle inequality gives

$$
\begin{aligned}
\lVert y - a \rVert &\le \lVert y - x \rVert + \lVert x - a \rVert \\
&< r + \lVert x - a \rVert = R ,
\end{aligned}
$$

so $B_r(x) \subseteq B_R(a)$.

## Complements and closed sets

The *complement* of $A \subseteq \mathbb{R}^d$ is

$$
A^c = \mathbb{R}^d \setminus A = \{x \in \mathbb{R}^d : x \notin A\} .
$$

For example, if $A = (0, 1)$, then $A^c = (-\infty, 0] \cup [1, +\infty)$.

A set $C \subseteq \mathbb{R}^d$ is *closed* if its complement $C^c$ is open.

**When a set is not closed.** $C$ is not closed exactly when $C^c$ is not open: there is a point $x \notin C$ every ball around which contains points of $C$. Again, one such point is enough.

**Example: $[0, 1]$ is closed.** Let $x \in [0, 1]^c$. If $x < 0$, the ball of radius $-x/2$ around $x$ lies in $(-\infty, 0)$. If $x > 1$, the ball of radius $(x - 1)/2$ lies in $(1, +\infty)$. In both cases a ball around $x$ stays outside $[0, 1]$. So $[0, 1]^c$ is open, and $[0, 1]$ is closed.

## Open and closed are not opposites

A set may be open, closed, both or neither.

| Set | Open | Closed |
|:--|:--|:--|
| $(0, 1)$ | yes | no |
| $[0, 1]$ | no | yes |
| $[0, 1)$ | no | no |
| $\mathbb{R}$ | yes | yes |

**$[0, 1)$ is neither.** It is not open, since no ball around $0$ stays inside it. It is not closed, since its complement $(-\infty, 0) \cup [1, +\infty)$ is not open at the point $1$.

**$\emptyset$ and $\mathbb{R}^d$ are both open and closed.** $\mathbb{R}^d$ is open, since every ball lies in $\mathbb{R}^d$. $\emptyset$ is open, since it has no point at which the condition could fail. Each is the complement of the other, so each is also closed.

So "not open" does not mean "closed", and "not closed" does not mean "open". Each must be checked separately.

## Unions and intersections

**If $A$ and $B$ are open, then $A \cup B$ is open.** Let $x \in A \cup B$. If $x \in A$, some $B_r(x) \subseteq A \subseteq A \cup B$; the case $x \in B$ is the same.

**If $A$ and $B$ are open, then $A \cap B$ is open.** Let $x \in A \cap B$, and choose $r_A, r_B > 0$ with $B_{r_A}(x) \subseteq A$ and $B_{r_B}(x) \subseteq B$. Then $r = \min\{r_A, r_B\} > 0$, and $B_r(x) \subseteq A \cap B$.

**If $C$ and $D$ are closed, then $C \cap D$ and $C \cup D$ are closed.** By De Morgan's laws,

$$
(C \cap D)^c = C^c \cup D^c , \qquad (C \cup D)^c = C^c \cap D^c ,
$$

and $C^c$ and $D^c$ are open, so the two previous results apply.

By induction, the same holds for any finite number of sets: a finite union or intersection of open sets is open, and of closed sets is closed.

## Closed sets and limits of sequences

If every term of a convergent sequence lies in a set, must its limit lie in the set too? Not always: $x_n = 1/n$ lies in $(0, 1]$, but $x_n \to 0 \notin (0, 1]$. For closed sets the answer is yes, and this property characterises them.

**Theorem (sequential characterisation).** A set $C \subseteq \mathbb{R}^d$ is closed if and only if

$$
\bigl( x_n \in C \text{ for every } n \text{ and } x_n \to x \bigr) \implies x \in C .
$$

*If $C$ is closed, it contains the limits of its convergent sequences.* Suppose $x_n \in C$ for every $n$ and $x_n \to x$, but $x \notin C$. Since $C^c$ is open, there is $r > 0$ with $B_r(x) \subseteq C^c$. Since $x_n \to x$, every large enough $n$ has $\lVert x_n - x \rVert < r$, so $x_n \in C^c$. This contradicts $x_n \in C$.

*If $C$ is not closed, some sequence in $C$ converges to a point outside $C$.* Since $C^c$ is not open, there is $x \in C^c$ such that no ball $B_r(x)$ lies entirely in $C^c$. So for each $n \ge 1$, the ball $B_{1/n}(x)$ contains a point of $C$; choose one and call it $x_n$. Then $\lVert x_n - x \rVert < 1/n$, so $x_n \to x$, although $x \notin C$.

The theorem gives a second way to show that a set is not closed: exhibit one sequence in the set that converges to a point outside it. Note that it concerns *convergent* sequences only. A sequence in $C$ that has no limit in $\mathbb{R}^d$ says nothing about whether $C$ is closed.

## Closed balls

For $a \in \mathbb{R}^d$ and $R > 0$, the *closed ball* is

$$
\overline{B}_R(a) = \{x \in \mathbb{R}^d : \lVert x - a \rVert \le R\} .
$$

It is bounded, since $\lVert x \rVert \le \lVert x - a \rVert + \lVert a \rVert \le \lVert a \rVert + R$ for every $x$ in it.

It is closed. If $x_n \in \overline{B}_R(a)$ for every $n$ and $x_n \to x$, the triangle inequality gives

$$
\lVert x - a \rVert \le \lVert x - x_n \rVert + \lVert x_n - a \rVert \le \lVert x - x_n \rVert + R
$$

for every $n$. Since $\lVert x - x_n \rVert \to 0$, it follows that $\lVert x - a \rVert \le R$, so $x \in \overline{B}_R(a)$. By the sequential characterisation, $\overline{B}_R(a)$ is closed.

Recall from note 07 that a set $A \subseteq \mathbb{R}^d$ is *bounded* if there is $M > 0$ with $\lVert x \rVert \le M$ for every $x \in A$. Being bounded and being closed are different properties: a set may have either one without the other.

## Towards the Weierstrass theorem

Three facts are now in place, or about to be:

1. Every bounded sequence in $\mathbb{R}^d$ has a convergent subsequence (Bolzano–Weierstrass, note 07).
2. If a sequence lies in a closed set and converges, its limit belongs to that set.
3. Continuity, the subject of the next chapter, will let us pass from $x_n \to x$ to $f(x_n) \to f(x)$.

Together they lead to the existence of maximisers of continuous functions on sets that are closed and bounded. In economics, this route leads to the existence of optimal choices, and the Economic sets exercises of Tool 08 ask which familiar sets are open, which are closed and which are bounded.
