# Mathematical Foundations

For the artistic aims that guide this work, see [[Artistic Vision and Design Philosophy]].

The full authority for formulas and their canonical/candidate/research status is the [equation catalog](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md). This page collects the main dependency chain so a reader can understand why the pieces fit together.

## From Shore distance to a metric

Let $D(c)$ be signed distance to The Shore, positive Outside. With a positive floor $\epsilon$,

$$
\rho(c)=\sqrt{D(c)^2+\epsilon^2},\qquad
\sigma(c)=\log_2\frac{d_{\rm ref}}{\rho(c)}.
$$

The independent configuration is $c=x+iy$. The position-scale graph embeds it as $(x,y,\sigma(c))$. The adopted scale-relative metric, with $a=\lambda/\ln 2$, is

$$
G(c)=\rho(c)^{-2}\left(I+a^2\nabla\rho\nabla\rho^\mathsf{T}\right).
$$

The first factor measures coordinate displacements relative to the local ruler; the rank-one correction accounts for ruler changes. The corresponding ambient upper-half-space metric is hyperbolic, but the induced two-dimensional graph generally has variable Gaussian curvature.

A [Riemannian metric](https://en.wikipedia.org/wiki/Riemannian_manifold#Riemannian_metrics_and_Riemannian_manifolds) supplies a local way to measure lengths and angles; a [metric-space distance](https://en.wikipedia.org/wiki/Metric_space) compares points. The distinction matters here: $G$ measures a small displacement at one point, while intrinsic distance is obtained from lengths of paths between points. See [[Intrinsic Geometry and Navigation]] for an example and a proof. Smooth Riemannian terminology applies where the required regularity holds.

The positive floor makes the local ruler finite at Shore. It is a physical model parameter: it sets the minimum scale and crossing geometry. It does **not** make an arbitrary distance field globally smooth at medial axes or cut loci. The distinction between ideal distance and represented field is central to [[GeometryProvider and Numerical Accuracy]].

## Mechanics

The metric supplies both kinetic energy and the map between velocities and force/momentum covectors:

$$
K=\tfrac12 v^\mathsf{T}Gv,\qquad p=Gv.
$$

A time-independent potential $U$ and nonconservative covector $Q$ give the smooth-region equation

$$
\nabla_t v=-G^{-1}\nabla U+G^{-1}Q.
$$

The connection is derived from this same metric, and the continuous work-energy identity follows when its regularity and dynamics hypotheses hold. See [[Physics and Controls]] for numerical and control semantics.

## Two different questions about geometry

1. **Intrinsic geometry:** What does the chosen metric imply about length, distance, curvature and motion? Many such results are now machine checked; see [[Intrinsic Geometry and Navigation]].
2. **Perceptual geometry:** Does intrinsic displacement predict actual Julia appearance changes at resolved scales? This is a separate measurement problem ([#150](https://github.com/rhythmatician/FractalSync/issues/150), [#151](https://github.com/rhythmatician/FractalSync/issues/151), [#171](https://github.com/rhythmatician/FractalSync/issues/171)). The location-scale template comparison and obstructions in the [sensitivity note](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/161-sensitivity-preconditioning.md) motivate it but do not prove it for Julia rendering.

## Sources

- [Adopted metric and validation](https://github.com/rhythmatician/FractalSync/issues/120)
- [Lean scale-metric foundations, draft research](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/157-scale-metric.md)
- [Differential mechanics, draft research](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-differential-mechanics.md)
- [[Research Results]] — proof status and application links.
