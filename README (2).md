# Core varieties of moment matrices with low-degree column relations

These Wolfram Mathematica notebooks accompany the [manuscript](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf) by **Seonguk Yoo and Aljaž Zalar**. Example and theorem numbers refer to the version dated October 8, 2026.

The core variety of a truncated moment sequence is the union of the supports of all its representing measures. All seven examples use bivariate moments through degree six and have $\operatorname{rank} M(3)=9$. In six examples the core variety consists of nine points. In the seventh it contains an entire line.

## Irreducible cubics

Examples 20–25 realize case (ii) of Theorem 17. In each example, the sequence has a unique representing measure, and its nine atoms form the entire core variety.

| Example | Mathematica notebook | Curve | What to check |
| --- | --- | --- | --- |
| [20](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=16) | [Smooth Weierstrass cubic](Smooth-Weierstrass-unique-measure.nb) | $y^2=x(x^2+3)$ | `M3` has rank 9 and the auxiliary matrix `BVk` has rank 8. |
| [21](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=17) | [Neile’s parabola](NielParabola-pure-unique-measure.nb) | $y^2=x^3$ | The only positive semidefinite Hankel completion has $\gamma_1=761/280$. |
| [22](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=18) | [Nodal cubic](NodalCubic-pure-unique-measure.nb) | $y^2=x(x-1)^2$ | After the corner entry is adjusted, `M1`, `N1` and `N2` have ranks 9, 8 and 8, respectively. |
| [23](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=20) | [Cubic with an isolated point](IsolatedPointCubic-pure-unique-measure.nb) | $y^2=x^2(x-1)$ | The Schur complements are $2$ and $-2$. The atom at $(0,0)$ has mass $2$. |
| [24](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=21) | [Rational cubic of type 1](RationalCubicType1-pure-unique-measure.nb) | $xy^2-x+y=0$ | The generating polynomial has nine distinct real roots, all different from $\pm1$. |
| [25](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=23) | [Rational cubic of type 2](RationalCubicType2-pure-unique-measure.nb) | $xy=x^3+1$ | The expression `(tmax-tmin)^2-4*coefE` evaluates to zero, giving a unique admissible completion. |

## A line tangent to a circle

[Example 29](https://zalara.github.io/Papers/The_Core_variety_of_Lower_Degree_Moment_Sequences.pdf#page=28) uses the [line and circle notebook](Touching%20conic-plus-a-line.nb). The curve is $y(x^2+y^2-2y)=0$. The initial measure places unit mass at four points on the line and five on the circle. Varying the representing measure on the line while keeping the five circle atoms fixed shows why the **entire line** belongs to the core variety. The polynomial $y(2-y)(y-1)^2(2y-1)^2$ is nonnegative on the curve and has integral zero. Its zeros on the curve are precisely the line and the five selected points, as in Theorem 28(ii).

Near the end of the notebook, two consecutive cells assign values to `Mom`. Evaluate the following expression in a new cell immediately after each assignment.

```wolfram
{MatrixRank[Mom], Length[NullSpace[Mom]]}
```

The first assignment includes all nine points and gives `{9, 1}`. The second keeps only the five points on the circle and gives `{5, 5}`.

## Running the notebooks

1. Download the [repository ZIP](https://github.com/ZalarA/TMP-core-variety/archive/refs/heads/main.zip) and extract it, or download an individual `.nb` file from the links above.
2. Open the notebook in Wolfram Mathematica. Start a fresh kernel for each notebook. Several notebooks reuse symbols or clear global definitions.
3. Evaluate input cells in order with **Shift+Enter**. For Example 24, use the explicit assignments for `w` and `u` following `FindInstance` to reproduce the manuscript’s choice $\tau=23938/24013$ (called `w` in the notebook).

Some cells display numerical eigenvalues. To check singularity, apply `MatrixRank` or `NullSpace` to the original exact matrix before any numerical conversion.
