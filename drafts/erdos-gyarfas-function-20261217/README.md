# A Superlogarithmic Lower Bound for the Erdős–Gyárfás Function

**Manuscript:** *A superlogarithmic lower bound for the Erdős–Gyárfás function.*

[Read the PDF](./main.pdf) · [LaTeX manuscript](./main.tex)

## Overview

This is a preliminary research manuscript on the **Erdős–Gyárfás function**
$f(n,p,q)$, the minimum number of colours needed in an edge-colouring
of $K_n$ in which every copy of $K_p$ receives at least $q$ colours.

We focus on $f(n,4,3)$, the minimum number of colours in an edge-colouring
of $K_n$ with no copy of $K_4$ using at most two colours.

## Main result

The main result of the manuscript is a superlogarithmic lower bound: there exists
an absolute constant $c>0$ such that, for all sufficiently large $n$,

$$
f(n,4,3) > \log n\,(\log\log n)^c.
$$

The proof gives $c=1/1000$. This would answer the question of Erdős and
Gyárfás (1997) as to whether $f(n,4,3)=\omega(\log n)$.

## Relation to previous work

Erdős and Gyárfás posed this question in
[*A variant of the classical Ramsey problem*](https://doi.org/10.1007/BF01195000),
Combinatorica (1997), p. 460.
Mubayi obtained the upper bound $\exp(O(\sqrt{\log n}))$.
Kostochka and Mubayi proved a lower bound of order
$\log n/\log\log\log n$, subsequently improved to $\Omega(\log n)$
by Fox and Sudakov. The question also appears as Problem 3.25 in the
survey of Conlon, Fox and Sudakov.

## Outline of the argument

1. **Reduction to rainbow-clique-free colourings.** Pass to a large vertex
   set containing no large rainbow clique, using a reduction inspired by
   Fox and Sudakov.
2. **Partition trees.** Recursively split vertex sets into two large parts
   with a suitable dense, well-distributed colour between them. Mark each
   split by that colour; no colour can recur along a root-to-leaf path.
3. **Common marked colours.** Show that three appropriate randomly chosen
   paths in distinct trees must share many marked colours in expectation.
4. **Four-cycle densities.** Use the $(4,3)$-colouring condition to show
   that a common mark forces an increase in an appropriate four-cycle
   density under refinement. A multiscale counting argument bounds the
   number of common marks, yielding a contradiction.

## Keywords and related searches

Erdős–Gyárfás function; Erdős–Gyárfás problem; generalised Ramsey numbers;
generalized Ramsey numbers; $f(n,4,3)$; $(4,3)$-colourings;
almost monochromatic $K_4$; superlogarithmic lower bounds;
rainbow cliques; partition trees; common marked colours;
four-cycle densities; multiscale counting; Ramsey theory;
probabilistic combinatorics; extremal graph theory.

## AI assistance

This manuscript was prepared with AI assistance under the author's guidance.
