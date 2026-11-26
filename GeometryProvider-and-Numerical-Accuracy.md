# GeometryProvider and Numerical Accuracy

[ADR 0004](https://github.com/rhythmatician/FractalSync/blob/main/docs/adr/0004-scale-aware-mandelbrot-geometry-provider.md) specifies the destination geometry contract: Physics receives one coherent local value/gradient/Hessian jet with resolution, validity and provenance. Downstream ruler and metric derivatives are analytic consequences of that jet. The fixed raster is a migration bridge, not the intended deep-scale representation.

## Different representations, different evidence

| Representation | Role and evidence |
| --- | --- |
| Ideal signed distance | Mathematical reference to the actual Shore. Smooth derivative statements apply only where their hypotheses hold. |
| Raster bridge | Finite-resolution sampled field, with numerical stencil accuracy and validity obligations. |
| Experimental operational field | Immutable prepared coefficient asset, evaluated as a coherent quintic tensor field. Its actual jets describe that field. The experimental profile is not automatically approved as a production or true-distance authority. |
| Player-facing Map | Scale-relative local samples and optional residuals. Shares geometry evidence where justified but does not own Physics derivatives. |

[Issue #145](https://github.com/rhythmatician/FractalSync/issues/145) owns destination provider work; [PR #148](https://github.com/rhythmatician/FractalSync/pull/148) is the experimental prototype and has separate retention, reference-fidelity and adoption gates. [#108](https://github.com/rhythmatician/FractalSync/issues/108) owns Player-facing observation design.

## Exact operational field and numerical correspondence

The research package now identifies the literal mathematical floor-selected quintic tensor evaluator and proves global $C^4$ for a coherent coefficient lattice, including cell edges and vertices. Actual first and second derivatives agree with its selected jets. Mathematical full-halo addresses and finite-lattice extension independence are checked. A bounded lattice supplies explicit value, differential and Hessian query stability, including cross-cell queries. None of these statements proves global $C^5$, coherent joins of unrelated patches, machine index correctness, asset/mask coverage or floating-point accuracy.

For raw quadratic samples $Q$, the polynomial has the exact value bias $h_f^2\operatorname{tr}(H_Q)/4$, while reproducing the gradient and Hessian. Here $h_f$ is physical field spacing, not Physics timestep. This demonstrates why a coherent derivative implementation does not by itself certify distance or realm fidelity.

## Error budget chain

```text
Stored samples and asset identity
  -> selected polynomial and actual derivatives
  -> sample/reference, query and arithmetic error certificates
  -> coherent ruler, metric and connection bounds
  -> force/acceleration discrepancy and regional constants
  -> accepted trajectory and energy evidence
```

The checked reference adapter bounds value, gradient and Hessian errors under actual local reference derivatives, Hessian variation and selected-node sample accuracy. It retains the raw-sample bias and adds explicit query-displacement and reported-result errors. Later operational bounds propagate literal coefficient magnitudes into ruler, gradient, Hessian and acceleration norm/Lipschitz constants on a specified phase region. Force and machine correspondence remain premises. The exact-real field's smoothness does not manufacture a reference-distance or IEEE certificate.

For the experimental profile, preserve immutable asset identity and finite available support throughout a replay. Separate proven numerical certificates, empirical estimates and unavailable evidence. Do not use merely estimated accuracy to authorize hard pruning or skip unsupported queries.

## What normalized observations preserve

For an ideal 1-Lipschitz distance field $D$ and positive query scale $h$, the normalized field $M(u)=[D(x+hu)-D(x)]/h$ is zero at the anchor and varies by at most the distance between window coordinates. This bound does not automatically apply to an approximation returned by a GeometryProvider.

The Lean-checked results give a quadratic local approximation error when the actual differential has the stated bound on the full query segment. They also bound the effect of provider value errors and a recomputed ruler, provided the necessary error certificates hold. These are conditional mathematical contracts, not certificates that the current raster, floating-point evaluation, gradient, or Hessian meets them. A finite sampled window alone cannot universally certify the topology of the underlying Shore. See the [normalized-field analysis](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/162-normalized-distance-fields.md) and [provider stencil certificates](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/162-provider-stencil-certificates.md).

## A concrete fixture and its limits

At the earlier PR revision [`4b64913`](https://github.com/rhythmatician/FractalSync/commit/4b64913b9cf0f131beb9c29ae42214e28175dc1a), Lean checks all 256 literal coefficients of a nonconstant quadratic test fixture against its reference samples. For $P(x,y)=x^2+2xy-3y^2$, the reconstruction's reference is $P_h=P-h^2$: the bias must be included when comparing values. On the full half-open halo, the checked value, differential, and Hessian errors relative to $P_h$ are bounded by $2^{-48}$, $2^{-43}$, and $2^{-38}$ respectively; the differential and Hessian bounds use the coordinate maximum norm. A separate result gives the Euclidean gradient bound $2^{-43}$. See the [fixture provenance](https://github.com/rhythmatician/FractalSync/blob/4b64913b9cf0f131beb9c29ae42214e28175dc1a/docs/research/162-concrete-asset-instance.md) and [Lean fidelity statements](https://github.com/rhythmatician/FractalSync/blob/4b64913b9cf0f131beb9c29ae42214e28175dc1a/formal/FractalSync/ConcreteAssetFidelity.lean).

These bounds concern this mathematical fixture, not a production distance asset. The extraction model checks separately rounded binary64 operations against exact rational rounding, but compiled-Rust equality, possible fused operations, machine indexing, masks, and floating-point query evaluation remain separate obligations.

The later [local fixture analysis](https://github.com/rhythmatician/FractalSync/blob/23d7624038e5616fe20cad86f6b5c831232ef9a1/docs/research/162-local-fixture-bounds.md) uses the same biased quadratic reference to derive tighter field and derivative bounds on the selected position ball, including across spline cell boundaries. Those local bounds support the longer exact-real trajectory certificate; they do not broaden its asset or machine-arithmetic scope.

## Exterior ruler derivative research

The conformal ruler has a research certificate for escape-tail derivatives on a common parameter disk. The examples compare value, gradient, and Hessian stopping thresholds. See [the exterior jet study](Research-Results#shore-floor-exterior-jets-and-steering-budgets).

## Ownership and references

- [#167 — Map and GeometryProvider error budgets](https://github.com/rhythmatician/FractalSync/issues/167): common error aggregation and adaptive query/refinement decisions.
- [#181 — operational-provider correspondence](https://github.com/rhythmatician/FractalSync/issues/181): concrete asset, selection, arithmetic and reference evidence.
- [#178 — error-aware integration](https://github.com/rhythmatician/FractalSync/issues/178): use supported acceleration, region and state-error certificates.
- [Global evaluator](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/162-global-operational-field.md), [reference fidelity](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/162-operational-reference-fidelity.md), [finite asset halo](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/162-operational-halo.md), [ruler bounds](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-operational-ruler-bounds.md).

See [[Research Results]] for precise proof status and [[Physics and Controls]] for consumer semantics.
