# Intrinsic Geometry and Navigation

Intrinsic distance is the infimum of admissible path lengths in the regularized distance graph. It is not a claim about the time or Controls needed to reach a destination.

## Exact Shore distance

For a nonempty closed Shore $S$, let $d(x)=\operatorname{dist}(x,S)$ and $\rho=\sqrt{d^2+\epsilon^2}$. The unrestricted intrinsic distance from a point to the set $S$ has an exact scalar profile:

$$
F_{\epsilon,a}(r)=\int_0^r \frac{\sqrt{\epsilon^2+(1+a^2)t^2}}{\epsilon^2+t^2}\,dt,
\qquad
\operatorname{dist}_G(x,S)=F_{\epsilon,a}(d(x)).
$$

The closed form and nearest-point-segment attainment hold for the ideal unrestricted geometry. A restricted provider domain may exclude the attaining segment. A numerical distance query and floating evaluation require their own correspondence. The radial profile is useful for [#168](https://github.com/rhythmatician/FractalSync/issues/168), not a replacement for a general planner.

### Why a straight path reaches the Shore optimally

This result answers a special question: how far is a point from the Shore itself? It does not say that a straight line is the shortest path between arbitrary points. The metric changes with position, and leaving the Shore can even shorten some routes between points on it.

**Theorem.** Let $S$ be a nonempty closed subset of finite-dimensional Euclidean space, let $\epsilon>0$ and let $a$ be real. Among unrestricted [absolutely continuous paths](https://en.wikipedia.org/wiki/Absolute_continuity) from $x$ to $S$, the least intrinsic length is $F_{\epsilon,a}(d(x))$. A straight segment to any nearest point of $S$ attains it. Neither convexity of $S$ nor uniqueness of the nearest point is required.

**Proof idea.** Write $r(t)=d(\gamma(t),S)$ for the ordinary distance to the Shore along a path $\gamma$. Distance to a set is [1-Lipschitz](https://en.wikipedia.org/wiki/Lipschitz_continuity): it cannot change faster than the point travels. Consequently $|r'(t)|\leq\|\gamma'(t)\|$ almost everywhere. For the graph metric, its intrinsic speed $\ell(t)$ therefore obeys

$$
\ell(t)^2-\bigl(F'_{\epsilon,a}(r(t))\,r'(t)\bigr)^2
=\frac{\|\gamma'(t)\|^2-r'(t)^2}{r(t)^2+\epsilon^2}\geq0.
$$

Integrating gives $L(\gamma)\geq|F_{\epsilon,a}(r(1))-F_{\epsilon,a}(r(0))|=F_{\epsilon,a}(d(x))$. For a nearest point $p\in S$, the segment from $p$ to $x$ has distance to $S$ equal to its distance from $p$ at every point. Along that segment the inequality is an equality, so the lower bound is attained. The [formal research note](https://github.com/rhythmatician/FractalSync/blob/23d7624038e5616fe20cad86f6b5c831232ef9a1/docs/research/160-absolute-continuous-paths.md) gives the precise chain-rule and integration hypotheses.

## Arbitrary targets

The actual pairwise metric satisfies the displacement lower bound

$$
D_{\epsilon,a}(x,y)\ge \ln\left(1+\frac{\|x-y\|}{\rho(x)}\right).
$$

A path of length at most $R$ stays within the Euclidean outer envelope $\rho(x)(e^R-1)$ about its starting point. Combine symmetric displacement and radial-difference bounds for a cheap lower-bound heuristic; use the stronger radial sum only when a Shore crossing is established or unavoidable. Graph edge costs and numerical/provider evidence must justify any hard pruning. See [#138](https://github.com/rhythmatician/FractalSync/issues/138), [#169](https://github.com/rhythmatician/FractalSync/issues/169) and [#174](https://github.com/rhythmatician/FractalSync/issues/174).

The navigator provides guidance toward an acceptable target set; it does not apply forces, choose musical intent or promise dynamic reachability.

## Shore shortcuts and local charts

For an unrestricted flat Shore, two on-Shore endpoints at Euclidean separation $L\le\pi\epsilon$ have intrinsic distance $L/\epsilon$. Every minimizing AC path at or below that threshold is a monotone traversal of the Shore segment (pauses allowed). For $L>\pi\epsilon$, strictly shorter paths exist. The exact threshold is now checked; the classification of all above-threshold minimizers and global cut locus remain conventional research.

For an embedded smooth curve, a sufficient normal radius can be derived from a bound $L_c$ on tangent derivative variation, a speed lower bound $v$, patch width $\delta$, and remote separation $d_{\rm remote}>0$. With $m=v-L_c\delta/2>0$ and $L_c>0$,

$$
R=\min\left(\frac{m^2}{L_c},\frac{d_{\rm remote}}{2}\right).
$$

Inside the certified radius the nearest foot is unique; at its boundary uniqueness is not guaranteed. The full-Shore separation requirement cannot be replaced by a small local curvature estimate or a finite sample window. Under additional smooth normal-chart hypotheses the actual metric, connection and curvature transfer. See [#172](https://github.com/rhythmatician/FractalSync/issues/172) for analytic benchmarks.

## Removing the floor

At fixed off-Shore endpoints in the same complementary component, distances tend to the unregularized path metric as $\epsilon\downarrow0$. Distinct endpoints in different components, or with either endpoint on Shore, separate to infinite distance. This is a geometric limit, not a proposal to set the runtime floor to zero. The newer minimizing-path result gives off-Shore attainment and subsequential convergence for constant-speed regularized minimizing selections under its fixed-pair hypotheses, not convergence of arbitrary selected velocities.

## What the radial profile tells us

In the unrestricted closed-set model, the radial profile gives the intrinsic distance to The Shore, not merely an approximation. The proof also gives a closed expression for the profile and a sharp additive bound for its logarithmic approximation. Scaling both the geometric distances and the positive floor by the same factor leaves the profile unchanged. These statements describe the ideal mathematical geometry; a restricted provider domain can invalidate the nearest-point path used to attain the distance.

The flat-Shore result is stronger than a local stability calculation: for two points on an infinite straight Shore, the threshold $L=\pi\epsilon$ separates distances for which a Shore segment is minimizing from distances admitting a strictly shorter excursion. At or below the threshold every minimizing path stays on the segment, although it may pause. The proof allows arbitrary absolutely continuous paths, including paths that backtrack or travel far from the Shore. Above the threshold, existence of a shorter path does not classify every minimizer or establish the global cut locus. See the [radial profile](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-radial-profile.md) and [flat-Shore minimum](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-flat-global-minimum.md).

## Turning on trap contours

The fixed second-iterate trap studies give exact contour lifts, near-saddle steering budgets, and a comparison of three metrics on prescribed arcs. See [the steering studies](Research-Results#shore-floor-exterior-jets-and-steering-budgets).

## Proof references (pinned research snapshot)

- [Exact radial profile](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-radial-profile.md) and [AC path infimum](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-absolute-continuous-paths.md)
- [Pairwise metric and floor limit](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-pairwise-metric-limit.md), [minimizing path limits](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-zero-floor-geodesics.md)
- [Exact flat threshold](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-flat-global-minimum.md)
- [Derived normal radii](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-derived-normal-radii.md) and [embedded connection/curvature](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/160-ambient-shore-connection.md)

These are mathematical results at the linked revision, not certification of runtime navigation. See [[Research Results]].
