# Glossary

Use the vocabulary in [CONTEXT.md](https://github.com/rhythmatician/FractalSync/blob/main/CONTEXT.md) and the [Domain Contract](https://github.com/rhythmatician/FractalSync/blob/main/docs/DOMAIN_CONTRACT.md). This is a reader's guide; those source documents remain the glossary authority. More precise mathematical symbols and status labels are defined in the [equation catalog](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md).

| Term | Working meaning |
| --- | --- |
| The Map | Mandelbrot parameter space, the atlas of Julia sets. |
| The Shore | Mandelbrot boundary. Inside/Outside describe the two membership realms, not numerical validity of a geometry query. |
| $c$ | Complex parameter, normally the rider's configuration. In the proposed deployed probe, distinguish rider position $b$ from rendered parameter $c_J$. |
| Player | Learned controller that interprets music through the available Controls. |
| Controls | Bounded, human-plausible actions interpreted by Physics or the presentation system. |
| Physics | Deterministic dynamics of the physical configuration; does not interpret music directly. |
| Energy / Brightness | Musical loudness and high-frequency character, respectively, in the domain vocabulary. Mechanical energy is a distinct physical quantity. |
| Section / Transition | Musical structural interval and its handoff to another interval. |
| Hands off | The Player ceases applying actions; Physics continues. |
| Local ruler $\rho$ | Positive regularized measure of local geometric scale. |
| Mandelbrot scale $\sigma$ | Derived logarithmic scale of the local ruler, not a free coordinate and not Julia zoom. |
| GeometryJet | A coherent local value/gradient/Hessian sample with resolution and validity provenance. |
| Operational field | Experimental smooth field represented by a prepared coefficient asset. Its derivatives describe that field; true Shore correspondence is separate. |
| Intrinsic length | Length measured in the adopted geometry, not coordinate displacement or mechanical work. |
| Covariant transport | Comparing directions along an actual path using the metric-compatible connection. |
| Gesture epoch | A valid phase-reference interval for the intrinsic gesture stream. A reset does not preserve arbitrary absolute phase. |
| DIAG / OBS | Diagnostic evidence versus a deliberately accepted model observation channel; diagnostic availability does not authorize a new input. |

## Distinctions to preserve

- Musical Energy is not mechanical energy $E=K+U$. Coordinate velocity is not the generalized momentum covector $p=Gv$.
- Signed Shore distance, its regularized ruler, normalized Map residuals, and escape/sensitivity proxies have different meanings.
- The physical manifold is two-dimensional. The position-scale embedding is not an independent three-dimensional action space.
- A geometric route, dynamically reachable trajectory, and rendered Julia gesture are not interchangeable.
- A proof about an ideal field or a concrete polynomial does not certify a floating-point execution or musical perception.

See [[Mathematical Foundations]], [[Physics and Controls]] and [[The Player and Audio]] for the relevant mathematical and architectural contexts.
